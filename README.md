# UpWay

Sistema web de gestão de encomendas para condomínios, desenvolvido como Trabalho de Conclusão de Curso (TCC) do Técnico em Informática no Colégio Clóvis Bevilacqua (2026).

O porteiro registra a encomenda, o morador é avisado e gera um **token de retirada** quando está indo à portaria. Na retirada, o porteiro valida o token (digitado ou lido pela câmera) e a encomenda é dada como entregue. Cada passo fica registrado.

## Meu papel

Liderei o projeto e desenvolvi o sistema: modelagem do banco de dados, back-end em PHP, telas do morador e do porteiro, e o início da migração do painel do porteiro para Python (Flask). Também conduzi a pesquisa com 43 moradores que guiou os requisitos.

## Funcionalidades

- Cadastro e login de moradores, porteiros e administradores, com senhas protegidas por `password_hash()`
- Controle de tentativas de login
- Cadastro de encomendas na portaria com notificação ao morador
- Token de retirada com validade, gerado pelo morador
- Validação do token na portaria (digitação ou câmera)
- Painel do porteiro com métricas e fluxo de status da encomenda (recebida, notificada, token gerado, retirada)
- Log de auditoria das ações

## Tecnologias

PHP 8 (PDO) · MySQL · Python (Flask, PyMySQL) · HTML, CSS e Bootstrap · XAMPP

## Banco de dados

8 tabelas: `towers`, `units`, `users`, `packages`, `pickup_tokens`, `notifications`, `audit_logs` e `login_attempts`. O script está em [`database/upway_db.sql`](database/upway_db.sql).

## Como rodar localmente

1. Instale o [XAMPP](https://www.apachefriends.org/) e copie esta pasta para `htdocs`.
2. Importe `database/upway_db.sql` no MySQL (phpMyAdmin).
3. Por padrão o sistema conecta como `root` sem senha. Se o seu MySQL tiver outra configuração, defina as variáveis de `.env.example` no ambiente (nunca escreva senhas no código).
4. Acesse `http://localhost/<pasta-do-projeto>/login.php`.

Painel Flask do porteiro (em desenvolvimento):

```bash
cd porteiro_app
pip install flask pymysql
python app.py
```

## Projetos relacionados

- [sorteio-upway](https://github.com/lira481/sorteio-upway): sistema de sorteio por QR Code usado na apresentação do TCC.

## Autor

Felipe Mendonça de Lira · [LinkedIn](https://www.linkedin.com/in/felipe-lira-dev) · [GitHub](https://github.com/lira481)

Projeto originalmente versionado na conta do grupo do TCC.
