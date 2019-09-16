Necesaj iloj
===
* Ruby >= 2.6.1
* Ruby on Rails 5.2
* PostgreSQL >= v11

Kiel instali?
===

Jen la paŝoj por instali en Linux Ubuntu 18.04 LTS.

1) Uzu [RVM](https://rvm.io) (sugesto) por pli bone kontroli la version de Ruby.

     rvm install 2.6.1
     rvm use --default 2.6.1

2) 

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