##  DB schema design (postgreSQL)
```sql
CREATE TYPE gender_enum AS ENUM ('M', 'F');

DROP TABLE IF EXISTS `t_user`;
CREATE TABLE `t_user` (
  `id` serial NOT NULL COMMENT 'id',
  `birthday` date NOT NULL COMMENT 'birthday',
  `first_name` varchar(20) NOT NULL COMMENT 'first_name',
  `last_name` varchar(20) NOT NULL COMMENT 'last_name',
  `email` varchar(50) NOT NULL COMMENT 'email should be unique',
  `gender` gender_enum NOT NULL COMMENT 'gender using enum',
  `password` varchar(50) NOT NULL COMMENT 'password, max for 20 char',
  `memory_size` bigint UNSIGNED DEFAULT 1073741824 COMMENT 'total space default 1G',
  `used_size` bigint UNSIGNED DEFAULT 0 COMMENT 'used space',
  `created_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'create time',
  `is_blocked` boolean NOT NULL DEFAULT false COMMENT 'is blocked or not, if yes, user cannot login'
  PRIMARY KEY (`id`)
) COMMENT 'user information table';

DROP TABLE IF EXISTS `t_admin`;
CREATE TABLE `t_admin` (
  `id` serial  COMMENT 'id',
  `name` varchar(20) NOT NULL COMMENT 'name',
  `password` varchar(50) NOT NULL COMMENT 'password, max for 50 char',
  `created_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'create time',
  PRIMARY KEY (`id`)
) COMMENT 'admin information table';

DROP TABLE IF EXISTS `origin_file`;
CREATE TABLE `origin_file` (
  `origin_file_id` INT(11) PRIMARY KEY COMMENT 'origin_file_id',
  `file_md5` CHAR(32) NOT NULL UNIQUE COMMENT 'md5',
  `file_size` BIGINT(20) UNSIGNED NOT NULL COMMENT 'file_size in byte',
  `suffixe` varchar(10) NOT NULL DEFAULT 'txt' COMMENT 'file suffixes'
  `file_count` INT(11) UNSIGNED DEFAULT 1 COMMENT 'refer count',
  `source` varchar(10) NOT NULL COMMENT 'where the file stored. eg, s3'
  `create_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'time created',
  `modify_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'modify_time'，
    PRIMARY KEY (`origin_file_id`)
) COMMENT 'original file information table';

DROP TABLE IF EXISTS `t_config`;
CREATE TABLE `t_config` (
   `key` LTREE PRIMARY KEY NOT NULL COMMENT 'config path. eg, s3.username',
   `value` TEXT COMMENT 'value'
) COMMENT 'store the configuration, key value pair';

CREATE TYPE share_enum AS ENUM ('public', 'pwd');

DROP TABLE IF EXISTS `t_share`;
CREATE TABLE `t_share` (
    `id` serial PRIMARY KEY NOT NULL COMMENT 'id',
    `user_id` INT(11) UNSIGNED NOT NULL COMMENT 'owner id',
    `file_id` INT(11) UNSIGNED NOT NULL COMMENT 'shared file id',
    `share_type` share_enum NOT NULL DEFAULT 'public' COMMENT 'share type. [public][password]',
    `share_pass` VARCHAR(30) DEFAULT '' COMMENT 'password',
    `create_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'create_time',
	`modify_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'modify_time',
	`download_count` INT(11) UNSIGNED NOT NULL DEFAULT 0 COMMENT 'download_count',
	`download_limitation` INT(11) NOT NULL DEFAULT '-1' COMMENT 'download count limitation, [-1] means infinit'
    `share_deadline` TIMESTAMP NOT NULL COMMENT 'expired time, every share must have an expire time',
    `share_key` VARCHAR(255) NOT NULL COMMENT 'string that store in redis as the key',
) COMMENT 'share table'


CREATE TABLE `UpdateLog` (
  user_id INT(11) not null COMMENT 'user_id',
  operation varchar(200) not null COMMENT 'operation msg',
  time TIMESTAMP not null COMMENT 'time',
) COMMENT 'this table may using csv as its data file';

CREATE TYPE file_type_enum AS ENUM ('DOCUMENT','AUDIO','VIDEO','IMG');

CREATE TYPE file_status_enum AS ENUM ('NORMAL','DELETED','SHARED');

CREATE TABLE `user_file` (
    `file_id` serial PRIMARY KEY NOT NULL COMMENT 'id',
    `user_id` INT(11) NOT NULL COMMENT 'user_id',
    `dir_id` INT(11) NOT NULL COMMENT 'id of the dir it belongs to',
    `origin_id`INT(11) NOT NULL COMMENT 'origin_file_id',
    `file_name` VARCHAR(255) NOT NULL COMMENT 'file_name',
    `file_type` file_type_enum NOT NULL DEFAULT 'DOCUMENT' COMMENT 'file type',
    `suffixe` varchar(10) NOT NULL DEFAULT 'txt' COMMENT 'file suffixes when it first upload'
    `file_status` file_status_enum NOT NULL DEFAULT NORMAL COMMENT 'file_status [normal,delete, shared]',
    `create_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'create_time',
    `modify_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'modify_time',
    `delete_time` TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'delete time',
) COMMENT 'user file table';

CREATE TABLE `user_dir` (
    `dir_id` serial PRIMARY KEY NOT NULL COMMENT 'id',
    `user_id` INT(11) NOT NULL COMMENT 'user_id',
    `path` LTREE NOT NULL COMMENT 'dir path',
    `create_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'create_time',
    `modify_time` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'modify_time',
    `delete_time` TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'delete time',
	`is_delete` boolean NOT NULL DEFAULT false COMMENT 'is_delete',
	`is_default` boolean NOT NULL DEFAULT false COMMENT 'default, every user will have an default dir called root',
) COMMENT 'user file table';

```