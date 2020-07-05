Steven y Eyleen

Create database bdproyectoredes;

use bdProyectoRedes;

create table usuario(

    id int auto_increment primary key not null,

    nombreusuario varchar(100) not null,

    contrasenna varchar(100) not null

);

select * from usuario

DELIMITER $$

create procedure insertarUsuario(IN nombreUsuario varchar(100), IN contrasena varchar(100))

BEGIN

	INSERT INTO usuario(nombreusuario,contrasenna) VALUES(nombreUsuario, contrasena);

END$$

DELIMITER ;

DELIMITER $$

create procedure obtenerUsuario(IN nombreUsuarioO varchar(100))

BEGIN

	SELECT * from usuario WHERE nombreUsuario = nombreUsuarioO;

END$$

DELIMITER ;
