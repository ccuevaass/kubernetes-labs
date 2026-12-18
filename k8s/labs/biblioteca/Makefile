# Makefile de la biblioteca de Villanorte
# Uso: make <objetivo> [ENTORNO=desarrollo|produccion]

.RECIPEPREFIX = >
.DEFAULT_GOAL := help

ENTORNO ?= desarrollo

ifeq ($(ENTORNO),desarrollo)
NAMESPACE := biblioteca-dev
else ifeq ($(ENTORNO),produccion)
NAMESPACE := biblioteca-prod
else
$(error ENTORNO tiene que ser desarrollo o produccion)
endif

VARIANTE := overlays/$(ENTORNO)

.PHONY: help ver validar deploy test estado borrar todo

help: ## Muestra esta ayuda
> @echo "Uso: make <objetivo> [ENTORNO=desarrollo|produccion]   (entorno actual: $(ENTORNO))"
> @grep -E '^[a-z]+:.*## ' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*## "} {printf "  %-8s %s\n", $$1, $$2}'

ver: ## Muestra el YAML final de la variante sin aplicarlo
> kubectl kustomize $(VARIANTE)

validar: ## Comprueba que las dos variantes se generan sin errores
> @for v in desarrollo produccion; do kubectl kustomize overlays/$$v > /dev/null && echo "overlays/$$v: OK" || exit 1; done

deploy: ## Aplica la variante y espera a que los dos Deployments estén listos
> kubectl apply -k $(VARIANTE)
> kubectl -n $(NAMESPACE) rollout status deployment/web --timeout=120s
> kubectl -n $(NAMESPACE) rollout status deployment/catalogo --timeout=120s

test: ## Comprueba desde un Pod temporal que web y catalogo responden por su Service
> kubectl -n $(NAMESPACE) run prueba --rm -i --restart=Never --image=curlimages/curl:8.11.1 --command -- sh -c 'sleep 3; curl -sf --retry 5 --retry-connrefused --retry-delay 2 -o /dev/null http://web && echo "web: responde" && echo -n "catalogo: " && curl -sf --retry 5 --retry-connrefused --retry-delay 2 http://catalogo'

estado: ## Muestra los Deployments y Services de la biblioteca en todos los namespaces
> kubectl get deployments,services -A -l part-of=biblioteca -L entorno

borrar: ## Borra la variante indicada
> kubectl delete -k $(VARIANTE) --ignore-not-found

todo: validar deploy test ## Ejecuta validar, deploy y test, en ese orden
