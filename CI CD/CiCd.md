CI\CD - это подход, выстраивание инфраструктуры, суть которого максимально автоматизировать всё что можно между написанием приложения и выпуском его в рабочую среду ([prod](Prod), test, [dev](Dev)).

[CI](CI) и CD

Набор действий описанный ниже называется [пайплайном (Pipeline)](Pipeline.md).

![[Pasted image 20261215110212.png|688]]

# Структура CICD
| Компонент                 | Назначение                         | Примеры                            |
| ------------------------- | ---------------------------------- | ---------------------------------- |
| [Repository](Репозиторий) | Хранение исходного кода            | GitLab, GitHub                     |
| CI/CD Engine              | Управление [пайплайнами](Pipeline.md) | GitLab CI, Jenkins, GitHub Actions |
| Runner / Agent            | Исполнение заданий пайплайна       | GitLab Runner                      |
| Artifact Registry         | Хранение результатов сборки        | Harbor, Nexus                      |
| Target Environment        | Среда развёртывания                | Linux, Docker, Kubernetes          |
| Secrets Storage           | Хранение секретов                  | Vault, CI/CD Variables             |
