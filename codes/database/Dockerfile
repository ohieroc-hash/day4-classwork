FROM postgres:15-alpine

COPY init-database.sql /docker-entrypoint-initdb.d/

# set environemt variables

ENV POSTRES_DB=nimc_db
ENV POSTGRES_USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_passord

EXPOSE 5432