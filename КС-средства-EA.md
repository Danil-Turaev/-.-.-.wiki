Во время работы с КС средством были созданы таблицы, схема и скрипт.

Таблицы:
* boat

![](https://sun9-46.userapi.com/impg/8QURzrExDQrkaNWxcz_umNdPIn35qO3vlluLhQ/h-ITcWwbjPY.jpg?size=1102x178&quality=96&proxy=1&sign=cc1f4b25fa6ef7f44e8ef31139ea1eeb&type=album)

* catch

![](https://sun9-72.userapi.com/impg/epNMmySWxKblTi2HD42pegAIW0m0mbTUnPDtAQ/fEDtpBCrGN8.jpg?size=1099x179&quality=96&proxy=1&sign=6c7f46e342a91bb548553649bd8c2071&type=album)

* fishman

![](https://sun9-65.userapi.com/impg/jOroKRuT4-kWEmsKDIToLmffqwRT3Jh3-p20fw/7lSCQkFvxMI.jpg?size=1097x183&quality=96&proxy=1&sign=1d9577c726b21196d13e741a4e4fb64f&type=album)

* team

![](https://sun9-56.userapi.com/impg/1FKNveBz5tLxh6LHi1lVPJE1wFmdI6j30N7cmA/z1yYN5LKgWw.jpg?size=1099x177&quality=96&proxy=1&sign=a9c867ae6772faac39cc9dcddd750129&type=album)

* Схема

![](https://sun9-33.userapi.com/impg/MEgr3F7zKhw9PjuXPJETLpltGeJ-FxZ1TatvpQ/DV_IyFRoMrE.jpg?size=428x425&quality=96&proxy=1&sign=0896121c49746e9024836b6eab703902&type=album)

Скрипт : 

'~~~~ SET FOREIGN_KEY_CHECKS=0
; 
/* Drop Tables */

DROP TABLE IF EXISTS `boat` CASCADE
;

DROP TABLE IF EXISTS `catch` CASCADE
;

DROP TABLE IF EXISTS `fishman` CASCADE
;

DROP TABLE IF EXISTS `team` CASCADE
;

/* Create Tables */

CREATE TABLE `boat`
(
	`id_boat` INT NOT NULL AUTO_INCREMENT,
	`type` VARCHAR(30) NOT NULL,
	`displacement` INT NOT NULL,
	`date_of_construction` DATE NOT NULL,
	`name` VARCHAR(30) NOT NULL,
	CONSTRAINT `PK_boat` PRIMARY KEY (`id_boat` ASC)
)

;

CREATE TABLE `catch`
(
	`release_date` DATE NOT NULL,
	`id_fishman` INT NOT NULL,
	`id_boat` INT NOT NULL,
	`return_date` DATE NOT NULL,
	`weight_` DOUBLE(10,3) NOT NULL,
	CONSTRAINT `PK_catch` PRIMARY KEY (`release_date` ASC)
)

;

CREATE TABLE `fishman`
(
	`id_fishman` INT NOT NULL AUTO_INCREMENT,
	`full_name` VARCHAR(100) NOT NULL,
	`address` VARCHAR(50) NULL,
	`telephone` VARCHAR(20) NULL,
	`gender` VARCHAR(3) NOT NULL,
	CONSTRAINT `PK_fishman` PRIMARY KEY (`id_fishman` ASC)
)

;

CREATE TABLE `team`
(
	`id_boat` INT NOT NULL,
	`id_fishman` INT NOT NULL,
	`position` VARCHAR(30) NULL,
	`date_of_receipt` DATE NULL,
	`date_of_deduction` DATE NULL
)

;

/* Create Primary Keys, Indexes, Uniques, Checks */

ALTER TABLE `catch` 
 ADD INDEX `IXFK_catch_boat` (`id_boat` ASC)
;

ALTER TABLE `catch` 
 ADD INDEX `IXFK_catch_fishman` (`id_fishman` ASC)
;

ALTER TABLE `team` 
 ADD INDEX `IXFK_team_boat` (`id_boat` ASC)
;

ALTER TABLE `team` 
 ADD INDEX `IXFK_team_fishman` (`id_fishman` ASC)
;

/* Create Foreign Key Constraints */

ALTER TABLE `catch` 
 ADD CONSTRAINT `FK_catch_boat`
	FOREIGN KEY (`id_boat`) REFERENCES `boat` (`id_boat`) ON DELETE Restrict ON UPDATE Restrict
;

ALTER TABLE `catch` 
 ADD CONSTRAINT `FK_catch_fishman`
	FOREIGN KEY (`id_fishman`) REFERENCES `fishman` (`id_fishman`) ON DELETE Restrict ON UPDATE Restrict
;

ALTER TABLE `team` 
 ADD CONSTRAINT `FK_team_boat`
	FOREIGN KEY (`id_boat`) REFERENCES `boat` (`id_boat`) ON DELETE Restrict ON UPDATE Restrict
;

ALTER TABLE `team` 
 ADD CONSTRAINT `FK_team_fishman`
	FOREIGN KEY (`id_fishman`) REFERENCES `fishman` (`id_fishman`) ON DELETE Restrict ON UPDATE Restrict
;

SET FOREIGN_KEY_CHECKS=1
; ~~~~'