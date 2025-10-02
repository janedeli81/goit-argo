

Опис
Цей репозиторій містить GitOps-конфігурацію для розгортання MLflow у кластері EKS за допомогою ArgoCD.

---

Як розгорнути

1.Запустіть Terraform для ArgoCD** (у папці `terraform/argocd`):

bash
terraform init
terraform apply -var="cluster_name=mlops-eks-dev-v2"
Доступ до ArgoCD UI:

bash
Copy code
kubectl port-forward svc/argocd-server -n infra-tools 8080:80
Перейдіть: http://localhost:8080

Git push до цього репозиторію активує ArgoCD Application.

Перевірка
bash
Copy code
kubectl get applications -n infra-tools
kubectl get pods -n application
kubectl get svc -n application
Port-forward до MLflow:

bash
Copy code
kubectl port-forward svc/mlflow 5000:5000 -n application
Посилання
ArgoCD репозиторій: https://github.com/janedeli81/goit-argo

Application manifest: application.yaml