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
    ATLAS3_URL     := https://atlas.nextgenbmi.umsystem.edu/atlas3
else
    AWS_ACCOUNT_ID := 500206249851
    AWS_PROFILE    := app-web-dev
    WEBAPI_URL     := https://ohdsi-webapi-dev.nextgenbmi.umsystem.edu/WebAPI/
    ATLAS_URL      := https://atlas-dev.nextgenbmi.umsystem.edu/atlas
    ATLAS3_URL     := https://atlas-dev.nextgenbmi.umsystem.edu/atlas3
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


# None of these targets produce a file of the same name. Without .PHONY, macOS's
# case-insensitive filesystem matches `atlas`/`webapi` to the Atlas/ and WebAPI/
# directories and make reports "is up to date" without running anything.
.PHONY: aws-login docker-login atlas webapi \
	snowflake-ddl-results snowflake-ddl-achilles webapi-refresh webapi-sources \
	health-check-webapi health-check-atlas health-check-atlas3 \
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
# Web client image: legacy Atlas at /atlas + Atlas3 at /atlas3 ("/" redirects to /atlas3/).
# Step 1 builds legacy Atlas from its own Dockerfile; step 2 layers Atlas3 and the
# combined nginx config on top (webclient/Dockerfile). Both use the same WebAPI.
ATLAS_LEGACY_IMAGE := ohdsi-atlas-legacy:build

atlas:
	docker build --platform=linux/amd64 \
		-t $(ATLAS_LEGACY_IMAGE) \
		--no-cache \
		Atlas
	docker build --platform=linux/amd64 \
		-t $(ECR_REPO)/ohdsi-atlas:$(TAG) \
		-f webclient/Dockerfile \
		--build-arg ATLAS_IMAGE=$(ATLAS_LEGACY_IMAGE) \
		--build-arg WEBAPI_URL=$(WEBAPI_URL) \
		.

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
	curl -X GET "$(ATLAS_URL)"

health-check-atlas3:
	curl -X GET "$(ATLAS3_URL)/"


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