export AWS_PROFILE=cockpitio

init:
	terraform init -upgrade

validate:
	terraform validate

plan:
	terraform plan

apply:
	terraform apply

security:
	docker pull aquasec/trivy && docker run -v $(PWD):/myapp aquasec/trivy config /myapp

eks:
	aws eks --region eu-west-3 update-kubeconfig --name retail-store

destroy:
	terraform destroy