Necesaj iloj
===
* Ruby on Rails 5.2
* PostgreSQL >= v11

PostgreSQL
===

Kreu uzanto (kiel 'superuser' en neprodukta servilo) kaj pasvorto.

Redaktu la dosieron `config/database.yml` kaj aldonu la ĝustajn informojn:

    development:
      adapter: postgresql
      database: DB_NOMO
      host: localhost
      username: DB_UZANTO
      password: DB_PASVORTO

Rails
===
Se vi ne uzos SSL, redaktu en la dosieron `config/enviornment/development.rb' kaj ŝanĝo tion:

    config.force_ssl = true