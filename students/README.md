
Індивідуальний проєкт: DevOps Toolchain у дії

Автор: Софія Баран
Репозиторій: https://github.com/baransofiia1-ops/dev-ops-final-project

1. Призначення проєкту

Node.js-застосунок, який контейнеризований за допомогою Docker та автоматично розгортається на AWS EC2.
Проєкт демонструє повний DevOps-цикл:

• код і контроль версій (Git + GitHub);
• контейнеризація (Dockerfile + Docker Compose);
• CI/CD (GitHub Actions);
• інфраструктура як код (Terraform);
• хмарне середовище (AWS EC2).

2. Структура репозиторію

.github/workflows/ci.yml     # CI/CD пайплайн (GitHub Actions)
students/sofia-baran/
├── src/                     # код застосунку (Node.js)
├── infra/                   # Terraform (створення EC2 та Security Group)
├── Dockerfile               # збірка образу застосунку
├── docker-compose.yml       # запуск app + db
├── .dockerignore
├── .gitignore
└── README.md

3. Локальний запуск

Потрібно: Docker та Docker Compose.

git clone https://github.com/baransofiia1-ops/dev-ops-final-project.git
cd dev-ops-final-project/students/sofia-baran

# змінна з вашим логіном Docker Hub
export DOCKER_USERNAME=<ваш_логін>        # Windows PowerShell: $env:DOCKER_USERNAME="<ваш_логін>"

docker compose up -d --build

Застосунок буде доступний за адресою: http://localhost (або порт, вказаний у docker-compose.yml).

Зупинити: docker compose down.

4. Інфраструктура (Terraform)

Папка infra/ автоматично створює EC2-інстанс і Security Group (порти 22 та 80).

cd infra
terraform init
terraform plan
terraform apply

Після apply Terraform виведе публічний IP інстансу. Його потрібно зберегти у GitHub Secret EC2_HOST.
Знищити інфраструктуру: terraform destroy.

5. Деплой (CI/CD)

Пайплайн .github/workflows/ci.yml запускається при кожному push у гілку main:

1. Checkout: завантаження коду.
2. Find app directory: пошук папки з Dockerfile і docker-compose.yml.
3. Login to Docker Hub: авторизація через GitHub Secrets.
4. Build and push: збірка Docker-образу та публікація в Docker Hub (<DOCKER_USERNAME>/nodeapp:latest).
5. Copy compose file to EC2: копіювання docker-compose.yml на сервер по SSH.
6. Deploy on EC2: на сервері виконується docker compose pull та docker compose up -d.

Схема:

git push → GitHub Actions → Docker Hub → AWS EC2 (docker compose up -d)

6. Змінні середовища та GitHub Secrets

Налаштовуються в Settings → Secrets and variables → Actions:

Secret
Призначення
DOCKER_USERNAME
логін Docker Hub
DOCKER_TOKEN
токен доступу Docker Hub
AWS_ACCESS_KEY_ID
ключ доступу AWS (для Terraform)
AWS_SECRET_ACCESS_KEY
секретний ключ AWS (для Terraform)
EC2_HOST
публічний IP EC2-інстансу
EC2_SSH_KEY
приватний SSH-ключ (вміст .pem)

Змінні середовища застосунку (наприклад, налаштування БД) задаються в docker-compose.yml.

7. Безпека

Файли .pem, *.tfstate, .terraform/ та node_modules/ додані в .gitignore і не потрапляють у репозиторій.
Усі ключі й токени зберігаються лише в GitHub Secrets.

8. Перевірка роботи

Після успішного пайплайну застосунок доступний за адресою:

http://<EC2_HOST>

Статус запусків: вкладка Actions у репозиторії.