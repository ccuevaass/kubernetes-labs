# Biblioteca municipal de Villanorte en Kubernetes

Laboratorio de 2.º ASIR. La biblioteca municipal de Villanorte publica dos servicios internos en Kubernetes. Los manifiestos están organizados con Kustomize (una base y dos variantes, desarrollo y producción) y todo se gestiona con un Makefile.

- web: la página de la biblioteca, servida con nginx.
- catalogo: consulta del catálogo, simulada con `hashicorp/http-echo`, que responde con un texto fijo.

Lo he probado en un clúster k3d de 3 nodos (1 server y 2 agents, K3s v1.35.5) en Ubuntu sobre WSL2.

## Diagrama

Cada variante despliega lo mismo dentro de su propio namespace:

```mermaid
flowchart LR
    subgraph ns["Namespace biblioteca-dev / biblioteca-prod"]
        sw["Service web<br/>ClusterIP, puerto 80"] -->|targetPort http| dw["Deployment web<br/>nginx:1.27.5-alpine"]
        sc["Service catalogo<br/>ClusterIP, puerto 80"] -->|targetPort 5678| dc["Deployment catalogo<br/>hashicorp/http-echo:1.0.0"]
    end
```

| | Desarrollo | Producción |
|---|---|---|
| Namespace | biblioteca-dev | biblioteca-prod |
| Etiqueta `entorno` | desarrollo | produccion |
| Réplicas de web / catalogo | 1 / 1 | 3 / 2 |
| Texto del catálogo | ... [DESARROLLO] | ... [PRODUCCION] |
| Límite de memoria de web | 64Mi (el de la base) | 128Mi (el doble) |

## Estructura

```
biblioteca/
├── Makefile
├── README.md
├── base/
│   ├── kustomization.yaml          # agrupa los 4 objetos y añade part-of: biblioteca
│   ├── web-deployment.yaml
│   ├── web-service.yaml
│   ├── catalogo-deployment.yaml
│   └── catalogo-service.yaml
└── overlays/
    ├── desarrollo/
    │   ├── kustomization.yaml      # namespace, etiqueta, réplicas y parches
    │   ├── namespace.yaml
    │   └── catalogo-texto.yaml     # parche del texto
    └── produccion/
        ├── kustomization.yaml
        ├── namespace.yaml
        ├── catalogo-texto.yaml     # parche del texto
        └── web-memoria.yaml        # parche del límite de memoria de web
```

La base no lleva namespace y no se toca para ningún entorno. Las réplicas se cambian con el campo `replicas` de cada variante, y el texto y la memoria con parches.

## Cómo se usa el Makefile

El entorno se elige con la variable `ENTORNO`, que por defecto vale `desarrollo`:

```bash
make deploy                      # desarrollo
make deploy ENTORNO=produccion   # producción
```

| Objetivo | Qué hace |
|---|---|
| `help` | Muestra la ayuda. Es el objetivo por defecto. |
| `ver` | Muestra el YAML final de la variante, sin aplicarlo. |
| `validar` | Comprueba que las dos variantes se generan sin errores. |
| `deploy` | Aplica la variante y espera a que web y catalogo estén listos. |
| `test` | Desde un Pod temporal con curl, llama a `http://web` y `http://catalogo` por el nombre de su Service y muestra el texto del catálogo. Si algo no responde, falla. |
| `estado` | Muestra los Deployments y Services de la biblioteca en todos los namespaces. |
| `borrar` | Borra la variante indicada, con su namespace. |
| `todo` | Ejecuta `validar`, `deploy` y `test`, en ese orden. |

Para tener los dos entornos funcionando a la vez:

```bash
make todo && make todo ENTORNO=produccion
```

## Salida de `make estado` con los dos entornos desplegados

```
NAMESPACE         NAME                       READY   UP-TO-DATE   AVAILABLE   AGE   ENTORNO
biblioteca-dev    deployment.apps/catalogo   1/1     1            1           18m   desarrollo
biblioteca-dev    deployment.apps/web        1/1     1            1           18m   desarrollo
biblioteca-prod   deployment.apps/catalogo   2/2     2            2           89s   produccion
biblioteca-prod   deployment.apps/web        3/3     3            3           89s   produccion

NAMESPACE         NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE   ENTORNO
biblioteca-dev    service/catalogo   ClusterIP   10.43.158.89    <none>        80/TCP    18m   desarrollo
biblioteca-dev    service/web        ClusterIP   10.43.87.48     <none>        80/TCP    18m   desarrollo
biblioteca-prod   service/catalogo   ClusterIP   10.43.103.172   <none>        80/TCP    89s   produccion
biblioteca-prod   service/web        ClusterIP   10.43.42.24     <none>        80/TCP    89s   produccion
```

## Salida de `make test` en los dos entornos

Desarrollo (`make test`):

```
web: responde
catalogo: Catálogo de la Biblioteca de Villanorte [DESARROLLO]
pod "prueba" deleted from biblioteca-dev namespace
```

Producción (`make test ENTORNO=produccion`):

```
web: responde
catalogo: Catálogo de la Biblioteca de Villanorte [PRODUCCION]
pod "prueba" deleted from biblioteca-prod namespace
```

## Comprobaciones

### 1. Las dos variantes funcionando a la vez

Después de `make todo` y `make todo ENTORNO=produccion`, los Pods de los dos entornos conviven en el clúster:

```
$ kubectl get pods -A -l part-of=biblioteca
NAMESPACE         NAME                        READY   STATUS    RESTARTS   AGE
biblioteca-dev    catalogo-5f9468d9c7-pfxjn   1/1     Running   0          17m
biblioteca-dev    web-557d65b67d-pwdkd        1/1     Running   0          17m
biblioteca-prod   catalogo-6b469854f5-9gvjx   1/1     Running   0          40s
biblioteca-prod   catalogo-6b469854f5-lh9s5   1/1     Running   0          40s
biblioteca-prod   web-9f4b55bdb-c6mt2         1/1     Running   0          40s
biblioteca-prod   web-9f4b55bdb-plmq6         1/1     Running   0          40s
biblioteca-prod   web-9f4b55bdb-w5d9t         1/1     Running   0          40s
```

### 2. El texto correcto en cada entorno

`make test` devuelve `[DESARROLLO]` en desarrollo y `[PRODUCCION]` en producción (ver la salida de `make test` más arriba).

### 3. Las réplicas de cada namespace

`make estado` muestra web 1/1 y catalogo 1/1 en `biblioteca-dev`, y web 3/3 y catalogo 2/2 en `biblioteca-prod` (ver la salida de `make estado` más arriba).

### 4. La memoria de web duplicada en producción

Fragmento de la salida, con los recursos del contenedor de web:

```
$ make -s ver ENTORNO=produccion | grep -A12 "image: nginx"
        resources:
          limits:
            cpu: 200m
            memory: 128Mi
          requests:
            cpu: 50m
            memory: 32Mi
```

En desarrollo el límite sigue siendo `64Mi`, el de la base. El parche `web-memoria.yaml` solo cambia `limits.memory`. Las requests y el límite de CPU se mantienen.

### 5. Cambiar la versión de nginx en un único fichero

Cambié `nginx:1.27.4-alpine` por `nginx:1.27.5-alpine` solo en `base/web-deployment.yaml`. `git status` solo mostraba ese fichero modificado, y los dos entornos generaron ya la versión nueva sin tocar los overlays:

```
$ make -s ver | grep "image: nginx"
      - image: nginx:1.27.5-alpine
$ make -s ver ENTORNO=produccion | grep "image: nginx"
      - image: nginx:1.27.5-alpine
```

Después de `make deploy` y `make deploy ENTORNO=produccion`:

```
NAMESPACE         NOMBRE     IMAGEN
biblioteca-dev    catalogo   hashicorp/http-echo:1.0.0
biblioteca-dev    web        nginx:1.27.5-alpine
biblioteca-prod   catalogo   hashicorp/http-echo:1.0.0
biblioteca-prod   web        nginx:1.27.5-alpine
```

### 6. Un fichero mal escrito en `resources`

Cambié a propósito `web-service.yaml` por `web-servicio.yaml` en `base/kustomization.yaml`. `make validar` falla porque no encuentra el fichero, y como `todo` empieza por `validar`, `make todo` se para ahí y no llega a ejecutar `kubectl apply`:

```
$ make todo; echo "Código de salida: $?"
error: accumulating resources: ... lstat .../biblioteca/base/web-servicio.yaml: no such file or directory
make: *** [Makefile:29: validar] Error 1
Código de salida: 2
```

Con `git checkout base/kustomization.yaml` el fichero volvió a su estado y `make validar` dio de nuevo `OK` en las dos variantes.

### 7. Borrar los dos entornos sin dejar rastro

```
$ make borrar && make borrar ENTORNO=produccion
namespace "biblioteca-dev" deleted
service "catalogo" deleted from biblioteca-dev namespace
service "web" deleted from biblioteca-dev namespace
deployment.apps "catalogo" deleted from biblioteca-dev namespace
deployment.apps "web" deleted from biblioteca-dev namespace
namespace "biblioteca-prod" deleted
service "catalogo" deleted from biblioteca-prod namespace
service "web" deleted from biblioteca-prod namespace
deployment.apps "catalogo" deleted from biblioteca-prod namespace
deployment.apps "web" deleted from biblioteca-prod namespace

$ kubectl get all -A -l part-of=biblioteca; kubectl get namespaces | grep biblioteca || echo "No queda ningún namespace de la biblioteca"
No resources found
No queda ningún namespace de la biblioteca
```

## Preguntas

### 1. ¿Por qué el namespace se crea en cada variante y no en la base?

Porque la base es lo que comparten los dos entornos, y el namespace es justo lo que tiene que ser distinto en cada uno. Si lo pusiera en la base, los dos entornos acabarían en el mismo namespace: no podrían convivir, porque los objetos se llaman igual (web y catalogo), y `make borrar` de un entorno se llevaría también el otro. Por eso cada variante tiene su `namespace.yaml` (`biblioteca-dev` o `biblioteca-prod`) y el campo `namespace:` en su `kustomization.yaml`, que mete en ese namespace todos los objetos de la base. Así la base sirve para cualquier entorno sin cambiarla.

### 2. ¿Qué diferencia hay entre cambiar las réplicas con `replicas` y hacerlo con un parche?

El resultado en el clúster es el mismo, pero la forma de hacerlo no. El campo `replicas` del `kustomization.yaml` es específico para eso: solo hay que poner el nombre del Deployment y el número, en el mismo fichero de la variante, como hice con `web: 3` y `catalogo: 2` en producción. Un parche es un trozo de YAML aparte que se mezcla con el objeto de la base: tiene que repetir `apiVersion`, `kind`, el nombre y la estructura hasta llegar al campo, así que es más largo y es más fácil equivocarse. A cambio, un parche puede cambiar cualquier cosa, por eso lo uso para lo que `replicas` no puede hacer: el texto del catálogo (`catalogo-texto.yaml`) y el límite de memoria de web (`web-memoria.yaml`).

### 3. Si mañana hubiera un entorno de pruebas, ¿qué ficheros crearías y cuáles no tocarías?

Crearía la carpeta `overlays/pruebas/` con un `namespace.yaml` (por ejemplo `biblioteca-pruebas`), un `kustomization.yaml` con su namespace, la etiqueta `entorno: pruebas` y sus réplicas, y un `catalogo-texto.yaml` con el texto `[PRUEBAS]`. Si necesitara otro límite de memoria, añadiría también su propio parche. No tocaría nada de `base/` ni las variantes de desarrollo y producción. Lo único que cambiaría fuera de la carpeta nueva es el Makefile: añadir `pruebas` en el `ifeq` que elige el namespace y en el bucle de `validar`, para que también se compruebe.

## Problema que tuve

La primera versión de `make test` no mostraba nada: las peticiones funcionaban, pero el Pod de prueba terminaba antes de que `kubectl run -i` se conectara a él y la salida se perdía. Lo arreglé haciendo que el Pod espere 3 segundos (`sleep 3`) antes de las peticiones.

## Autor

Alejandro Cuevas Santiago, 2.º ASIR (Xtart). Laboratorio formativo con una biblioteca ficticia.
