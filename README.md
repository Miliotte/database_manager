# 🗄️ Administrador de Banco de Dados (IFRO)

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![brModelo](https://img.shields.io/badge/brModelo-555555?style=for-the-badge)

Exercícios e modelos produzidos no curso **Administrador de Banco de Dados** do IFRO.

## 📚 Módulos do curso

1. Conceitos gerais sobre banco de dados
2. Modelagem de banco de dados
3. Implementação de banco de dados em SQL
4. Manipulação de banco de dados em SQL

## 🧮 Tópicos praticados

- Modelo entidade-relacionamento (conceitual e lógico)
- `CREATE`, `ALTER TABLE` e `DROP`
- `INSERT`, `UPDATE`, `DELETE` e `SELECT`
- `INNER JOIN`
- Views, triggers (gatilhos) e procedures
- Backup

## 📂 Estrutura

```text
database_manager
 ├── ER/       # diagramas no brModelo (viação, costureira, dentista, restaurante...)
 └── Script/   # scripts SQL (dentista, escola, restaurante, mecânica, joins...)
```

## ▶️ Como usar

- Os diagramas `.brM` abrem no [brModelo](http://www.sis4.com/brModelo/).
- Os scripts `.sql` rodam no MySQL: `mysql -u root -p < Script/escola.sql`

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
