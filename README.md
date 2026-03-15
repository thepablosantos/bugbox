# BugBox 🐛

Laboratório de vulnerabilidades web para estudo de segurança ofensiva.

> ⚠️ **AVISO**: Este ambiente é intencionalmente vulnerável.
> Rode **apenas localmente**. Nunca exponha na internet.

---

## Labs disponíveis (v1.0)

| Lab | Dificuldade | Desafios |
|-----|------------|----------|
| HTML Injection | Fácil | 3 |
| XSS (Cross-Site Scripting) | Médio | 3 |
| SQL Injection | Médio | 3 |
| IDOR | Fácil | 2 |

---

## Como rodar

### Opção 1 — Docker (recomendado)

```bash
docker compose up --build
```

Acesse: http://localhost:5000

---

### Opção 2 — Python local

```bash
# Criar ambiente virtual
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows

# Instalar dependências
pip install -r requirements.txt

# Rodar
python run.py
```

Acesse: http://localhost:5000

---

## Flags

Cada desafio tem uma flag no formato `FLAG{...}`.
Encontre-a explorando a vulnerabilidade e insira no campo da página do lab.

---

## Estrutura

```
bugbox/
├── app/
│   ├── labs/
│   │   ├── html_injection/   # HTML Injection (3 desafios)
│   │   ├── xss/              # XSS refletido, stored, atributo
│   │   ├── sqli/             # Login bypass, UNION, ID enum
│   │   └── idor/             # Pedidos e perfis sem auth check
│   ├── templates/            # base.html, index.html, lab_shell.html
│   ├── static/style.css
│   ├── db.py                 # SQLite + seed data
│   └── routes.py             # Página inicial
├── run.py
├── Dockerfile
└── docker-compose.yml
```

---

## Adicionar novos labs

1. Crie `app/labs/nome_do_lab/` com `__init__.py`, `routes.py` e `templates/`
2. Registre o Blueprint em `app/__init__.py`
3. Adicione o lab à lista em `app/routes.py`
# bugbox
