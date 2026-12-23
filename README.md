# LifeDays — навчальний CI/CD

Навчальний Python-застосунок Flask для підрахунку кількості днів від дати народження. Репозиторій містить конфігурацію Jenkins Pipeline та GitHub Actions для автоматичного тестування.

## Що реалізовано

- Flask-застосунок і окрема функція розрахунку днів.
- Автоматизовані тести в каталозі `tests/`.
- `Jenkinsfile` з етапами Checkout, Dependencies, Tests, Package, Deploy і Smoke Test.
- GitHub Actions workflow `.github/workflows/ci.yml`: встановлення Python 3.12, залежностей, запуск pytest, створення архіву та завантаження артефактів.

## Перевірка через GitHub Actions

Workflow запускається автоматично після push у `main`, для pull request у `main`, або вручну через Actions → Python CI → Run workflow. Результат і артефакти дивіться у вкладці Actions відповідного запуску.

## Локальний запуск

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
.venv/bin/python -m flask --app app run --host 0.0.0.0
```

## Jenkins: вимоги до середовища

Jenkins Pipeline розрахований на заздалегідь підготовлену інфраструктуру:

- Jenkins Controller з Pipeline та SSH Agent plugins.
- Агент з міткою `linux-python`, Python 3, доступом до GitHub і PyPI.
- SCM credentials для читання репозиторію.
- SSH credential з ID `deploy-ssh`, який має доступ до deployment-сервера.
- На deployment-сервері мають бути створені каталоги `/opt/lifedays/incoming` і `/opt/lifedays/releases`, налаштовані Nginx та systemd unit з `config/`.

У поточному Jenkinsfile адреса deployment-сервера задана як `192.168.56.104`. Її потрібно замінити на адресу вашої навчальної VM, якщо вона інша. Не запускайте Pipeline з неперевіреними змінами, оскільки етап Deploy використовує SSH-доступ.

## Важливе розмежування

GitHub Actions — хмарна перевірка коду й пакування. Вона не встановлює Jenkins, не створює VM і не виконує deployment через Jenkins. Успішний GitHub Actions run не є доказом успішного Jenkins deploy.

Дати народження реальних людей у тестах не використовуються. Діапазони залежностей призначені для навчального прикладу, а не для відтворюваного production lockfile.
