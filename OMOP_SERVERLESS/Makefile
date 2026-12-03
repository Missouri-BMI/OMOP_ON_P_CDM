# ==========================================
# Environment Configuration
# ==========================================
# Default to 'dev' if ENV is not passed in the command line
ENV ?= dev

ifeq ($(ENV), prod)
    AWS_ACCOUNT_ID := 063312575449
    AWS_PROFILE    := app-web-prod
    WEBAPI_URL     := https://ohdsi-webapi.nextgenbmi.umsystem.edu/WebAPI/
    ATLAS_URL      := https://atlas.nextgenbmi.umsystem.edu/atlas
else
    AWS_ACCOUNT_ID := 500206249851
    AWS_PROFILE    := app-web-dev
    WEBAPI_URL     := https://ohdsi-webapi-dev.nextgenbmi.umsystem.edu/WebAPI/
    ATLAS_URL      := https://atlas-dev.nextgenbmi.umsystem.edu/atlas
endif

# Common AWS & ECR Variables
AWS_REGION := us-east-2
ECR_REPO   := $(AWS_ACCOUNT_ID).dkr.ecr.$(AWS_REGION).amazonaws.com
TAG        := latest

# Ares Variables
IMAGE_NAME         := ohdsi-ares
CONTAINER_NAME     := ohdsi-ares
HOST_DATA_DIR      := $(abspath ../OMOP_ON_PCORNET_CDM/output/data)
CONTAINER_DATA_DIR := /usr/share/nginx/html/ares/data


.PHONY: aws-login docker-login atlas webapi \
	snowflake-ddl-results snowflake-ddl-achilles webapi-refresh webapi-sources \
	health-check-webapi health-check-atlas \
	ares-build ares-run ares-stop ares-clean

# ==========================================
# AWS & Docker Login
# ==========================================
aws-login:
	aws sso login --profile $(AWS_PROFILE)

docker-login:
	aws ecr get-login-password --region $(AWS_REGION) --profile $(AWS_PROFILE) | \
	docker login --username AWS --password-stdin $(ECR_REPO)


# ==========================================
# Atlas & WebAPI Build
# ==========================================
# Atlas3 image, built from the Atlas3 checkout with its own Dockerfile and served at /atlas.
# Per-environment settings live in Atlas3/.settings/<env>/config-local.json (not in git): the
# WebAPI address and sign-in providers. The container listens on plain HTTP port 8080, behind
# the load balancer that terminates TLS.
atlas:
	docker build --platform=linux/amd64 \
		-t $(ECR_REPO)/ohdsi-atlas:$(TAG) \
		--no-cache \
		--build-arg CONFIG_LOCAL=.settings/$(ENV)/config-local.json \
		--build-arg CADDY_HOSTNAME=http://:8080 \
		--build-arg CADDY_TLS_DIRECTIVE="encode gzip" \
		Atlas3

webapi:
	docker build --platform=linux/amd64 \
		-t $(ECR_REPO)/ohdsi-webapi:$(TAG) \
		--no-cache \
		--build-arg ENV=$(ENV) \
		WebAPI


# ==========================================
# Utilities & Health Checks
# ==========================================
snowflake-ddl-results:
	curl -X GET "$(WEBAPI_URL)ddl/results?dialect=snowflake&schema=results&vocabSchema=cdm&tempSchema=temp&initConceptHierarchy=true" -o RESULTS_SNOWFLAKE.sql

snowflake-ddl-achilles:
	curl -X GET "$(WEBAPI_URL)ddl/achilles?dialect=snowflake&schema=results&vocabSchema=cdm" -o ACHILLES_SNOWFLAKE.sql

webapi-refresh:
	curl -X GET "$(WEBAPI_URL)source/refresh"

webapi-sources:
	curl -X GET "$(WEBAPI_URL)source/sources"

health-check-webapi:
	curl -X GET "$(WEBAPI_URL)info"

health-check-atlas:
	curl -X GET "$(ATLAS_URL)/"


# ==========================================
# Ares Local Container
# ==========================================
ares-build:
	docker build --rm -t $(IMAGE_NAME) Ares

ares-run:
	-@docker stop $(CONTAINER_NAME) >/dev/null 2>&1
	-@docker rm $(CONTAINER_NAME) >/dev/null 2>&1
	docker run --name $(CONTAINER_NAME) \
		-p 8081:80 \
		-v "$(HOST_DATA_DIR):$(CONTAINER_DATA_DIR):ro" \
		-d $(IMAGE_NAME)
	@echo "Ares is running at http://localhost:8081"

ares-stop:
	docker stop $(CONTAINER_NAME)

ares-clean:
	-docker rm -f $(CONTAINER_NAME)
	-docker rmi $(IMAGE_NAME)