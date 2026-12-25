# ProxyHunter DevSecOps Demo

Demonstração prática de uma **esteira DevSecOps completa rodando 100% no GitHub Actions**, combinando:

1. **Gitleaks** — detecção de segredos no repositório (`config/demo.env` + `.gitleaks.toml`).
2. **Semgrep** — SAST no código-fonte (`app/server.py`).
3. **Trivy** — análise da imagem Docker (`Dockerfile` + `requirements.txt`).
4. **ProxyHunter DAST** — executado em runtime contra o container recém-buildado usando a Action oficial `pwviptbl/ProxyHunter@main` (`mode: docker`, imagem pública `ghcr.io/pwviptbl/proxyhunter:latest`).
5. **ProxyHunter RBAC** — validação automatizada de controle de acesso (`check rbac` contra `security/rbac_policy.json`).

Todos os achados são publicados em **SARIF 2.1.0** na aba **Security → Code Scanning** do GitHub, além de um relatório completo no **Job Summary** do GitHub Actions e artefatos para download (`.pxh`, `.md`, `.sarif` e `JUnit XML`).

---

## Como funciona o Pipeline ([devsecops.yml](.github/workflows/devsecops.yml))

```text
Push / PR
  ├─ 1. Gitleaks (Secrets)           ──► reports/gitleaks.sarif
  ├─ 2. Semgrep (SAST Python/Flask)  ──► reports/semgrep.sarif
  ├─ 3. Docker Build + Trivy (Image) ──► reports/trivy.sarif
  ├─ 4. Subir container efêmero (127.0.0.1:5050)
  │     ├─ ProxyHunter DAST (GHCR)   ──► reports/dast.sarif + dast.md + dast.pxh + dast-junit.xml
  │     └─ ProxyHunter RBAC (GHCR)   ──► reports/rbac.md
  └─ 5. Security Gate Consolidado    ──► Job Summary + bloqueio de merge (exit 1)
```

---

## Onde ver os resultados no GitHub

- **Aba `Actions`** → abra o último run de **`DevSecOps Demo Pipeline`** → veja a tabela consolidada + relatório DAST + relatório RBAC direto no **Summary** e baixe `devsecops-reports` em **Artifacts** (inclui `dast.pxh` para abrir direto na GUI do ProxyHunter!).
- **Aba `Security → Code Scanning`** → todos os alertas de **Gitleaks**, **Semgrep**, **Trivy** e **ProxyHunter DAST** consolidados no painel nativo do GitHub.

---

## Como rodar a mesma demonstração localmente

```bash
# 1) Build e subir a aplicação demo (somente loopback 127.0.0.1:5050)
docker build -t demo-app:local .
docker run -d --rm --name demo-app --network host demo-app:local

# 2) Rodar ProxyHunter DAST via imagem GHCR
mkdir -p reports
docker run --rm --network host -u "$(id -u):$(id -g)" -v "$(pwd):/workspace" -w /workspace \
  ghcr.io/pwviptbl/proxyhunter:latest \
  dast http://127.0.0.1:5050 \
  --graphql-url http://127.0.0.1:5050/graphql \
  --ignore-file security/.proxyhunter-ignore.json \
  --project reports/dast.pxh \
  --report-md reports/dast.md \
  --sarif reports/dast.sarif \
  --fail-on High

# 3) Rodar verificação RBAC via imagem GHCR
docker run --rm --network host -u "$(id -u):$(id -g)" -v "$(pwd):/workspace" -w /workspace \
  ghcr.io/pwviptbl/proxyhunter:latest \
  check rbac --policy-file security/rbac_policy.json

# 4) Encerrar o container
docker rm -f demo-app
```

> ⚠️ **Aviso:** `app/server.py` é uma aplicação intencionalmente vulnerável apenas para fins educacionais e demonstração de pipelines DevSecOps em loopback (`127.0.0.1`). Nunca exponha fora de ambiente de laboratório.
