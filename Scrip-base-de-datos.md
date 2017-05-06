PostgresSQL VM -> 35.157.35.10

CREATE TABLE ciudadano( 
id serial unique PRIMARY KEY NOT NULL,
name VARCHAR(80), 
surname VARCHAR(80), 
mail VARCHAR(80), 
birthday DATE, 
address VARCHAR(80), 
nationality VARCHAR(80), 
DNI VARCHAR(80), 
password VARCHAR(80),
type VARCHAR(80));

CREATE TABLE sugerencia( 
id serial unique PRIMARY KEY NOT NULL, 
idCiudadano bigint REFERENCES ciudadano, 
title VARCHAR(20), 
num_votes bigint,
fecha DATE);

CREATE TABLE comentario( 
id serial unique PRIMARY KEY NOT NULL, 
idSugerencia bigint REFERENCES sugerencia,
idCiudadano bigint REFERENCES ciudadano, 
date DATE,
text varchar(200),
numero_votos bigint);

CREATE TABLE voteComment(
id serial unique PRIMARY KEY NOT NULL,
idComentario bigint REFERENCES comentario,
idCiudadano bigint REFERENCES ciudadano);

CREATE TABLE voteSuggestion(
id serial unique PRIMARY KEY NOT NULL,
idCiudadano bigint REFERENCES ciudadano,
idSugerencia bigint REFERENCES sugerencia)