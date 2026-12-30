![QI Certification](img/banner-qi-certification.webp)

# QI Certification

Ferramenta web de auditoria e certificação por área e subárea. Gera registros estruturados em **XML** e **JSON** (1 arquivo por envio) prontos para revisão via Pull Request, dupla auditoria e consolidação posterior em **TBL**.

> Web tool for expert-driven auditing and certification by area and subarea. Generates structured XML/JSON records ready for Pull Request review, two-stage auditing, and automated TBL consolidation.

## Fluxo de Auditoria (3 Etapas)

1. **Proposta (HTML local / `index.html`)**
   - O especialista seleciona a área principal e a subárea (com opção de especificar área/subárea customizada).
   - Define o estado (`pending`, `certified` ou `revoked`) e exporta um arquivo individual em **XML** ou **JSON** para evitar conflitos de merge.
2. **Revisão e Merge (PR / Branch de quarentena)**
   - O arquivo entra como proposta em branch/PR.
   - A validação de identidade real (`github.actor`), regras por área/subárea (`CODEOWNERS`) e checagens automáticas ficam na etapa de CI (`.github/workflows/audit.yml`).
3. **Consolidação (Commit final)**
   - Somente após o merge e o commit final do mantenedor o registro passa a contar como base consolidada para a geração automatizada do **TBL**.

## Estrutura Sugerida do Repositório

```text
.
├── index.html
├── README.md
├── registros/
│   ├── pending/
│   ├── certified/
│   └── revoked/
└── .github/
    └── workflows/
        └── audit.yml   # próxima etapa
```

## Observações de Segurança

- Não embutir tokens, `client_secret` ou credenciais no HTML/JS (ofuscação de JS não protege segredos no navegador).
- O campo `auditor_declarado` no XML/JSON é apenas declarativo até ser confrontado com a autenticação/autoria real no GitHub.
