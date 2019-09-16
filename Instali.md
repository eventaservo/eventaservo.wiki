Necesaj iloj
===
* Ruby >= 2.6.1
* Ruby on Rails 5.2
* PostgreSQL >= v11

Kiel instali?
===

Jen la paŝoj por instali en Linux Ubuntu 18.04 LTS.

Uzu [RVM](https://rvm.io) (sugesto) por pli bone kontroli la version de Ruby.

    rvm install 2.6.1
    rvm use --default 2.6.1

Instalu Postgres 11

    sudo tee /etc/apt/sources.list.d/pgdg.list <<END
    deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main
    END
    wget https://www.postgresql.org/media/keys/ACCC4CF8.asc
    sudo apt-key add ACCC4CF8.asc
    
    sudo apt-get update
    
    sudo apt-get install postgresql-11 postgresql-server-dev-11

Kreu la datumbazon en Postgres

    sudo -u postgres psql
    create user eventaservo password 'eventaservopv';
    create database eventaservo_devel owner eventaservo;

Klonu Eventan Servon el Github

    git clone https://github.com/eventaservo/eventaservo.git

Instalu Bundler kaj ĉiuj necesasaj ĝemoj

    cd eventaservo
    gem install bundler
    bundle install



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