# End-to-End DevSecOps Pipeline & Zero-Trust Kubernetes Platform

Полный контур безопасности жизненного цикла разработки ПО (SDLC) от локального коммита до Runtime-защиты в Kubernetes.

## Архитектура и стек технологий

1. **Shift-Left & Pre-Commit Security**
   - **Gitleaks** (`pre-commit` + GitHub Actions) — блокировка утечек секретов и токенов до попадания в историю Git.
2. **CI/CD Security Gates (GitHub Actions)**
   - **Semgrep** — статический анализ кода (SAST) на уязвимости Python/Flask.
   - **Trivy** — сканирование уязвимостей (SCA / Container Scan) и уменьшение поверхности атаки (Hardened Alpine, удаление лишних утилит сборки).
   - **OWASP ZAP** — динамическое тестирование безопасности (DAST) запущенного контейнера.
3. **Software Supply Chain Security**
   - **CycloneDX SBOM** — генерация спецификации компонентов образа.
   - **Sigstore Cosign** — цифровая подпись образов и криптографическая привязка аттестаций SBOM (In-Toto).
4. **IaC Audit & Kubernetes Admission Control**
   - **Checkov** — статический аудит Kubernetes-манифестов по CIS Benchmark.
   - **Kyverno (CEL Policies)** — блокировка неподписанных образов (`ImageValidatingPolicy`) и запрет запуска контейнеров от `root` (`ValidatingPolicy`).
5. **Zero-Trust Secrets Management & Networking**
   - **HashiCorp Vault + External Secrets Operator (ESO)** — динамическая инъекция секретов в под через **Kubernetes Auth Method (JWT ServiceAccount)** без статических токенов в кластере и Git (принцип Least Privilege).
   - **Kubernetes NetworkPolicy** — изоляция входящего и исходящего сетевого трафика (Default Deny Egress).
6. **Runtime Security, Alerting & Compliance**
   - **Falco (modern eBPF) + Falcosidekick UI** — мониторинг системных вызовов ядра Linux в реальном времени, кастомные правила обнаружения (Detection as Code) и визуализация инцидентов безопасности на веб-дашборде.
   - **Kube-bench** — аудит конфигурации узла по стандарту CIS Kubernetes Benchmark.
