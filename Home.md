# SMcompiler.exe

Source Mod Pawn Compiler Plugin Helper (далее Помощник) выполняет следующие функции: 
- Запускает компиляцию плагина SourceMod;

- Копирует на тест-сервер скомпилированный файл плагина и прочие файлы плагина (звуки, перевод фраз и т.п.) ;

- Перезапускает плагин на сервере и(или) TODO:перезапускает карту и(или) TODO:перезапускает сервер.

- TODO: Открывает лог работы сервера, лог ошибок SourceMod

- TODO: Позволяет отправлять команды на сервер

# Условия использования
Наличие папки с SourceMod.  *Далее для примера используется папка* ```C:\USERS\<UserName>\PROJECT\SOURCEMOD```

1.	Скачать файл дистрибутива  [SourceMod sourcemod-1.10.0-gitXXXX-windows.zip](https://www.sourcemod.net/downloads.php?branch=stable)

2.	Распаковать в какую-нибудь папку. *Далее для примера используется папка* ```C:\USERS\<UserName>\PROJECT\SOURCEMOD```

# Установка Помощника
1.	Скачать [SMcompiler.exe](https://github.com/k64t34/SourceModPawnCompilerPluginHelper/releases)
2.	Скопировать `SMcompiler.exe` и `smcmphlp.ini` в папку ```C:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting```
3.	Отредактировать в файле [`smcmphlp.ini`](https://github.com/k64t34/SourceModPawnCompilerPluginHelper/wiki/Config-file--smcmphlp.ini) пути к папкам SourceMod, библиотекам; адрес, логин, пароль к Source Dedicated Serverи т.п.  

# Исходные данные

1. Папка SourceMod. *Далее для примера используется папка* ```C:\USERS\<UserName>\PROJECT\SOURCEMOD```
2. Папка с плагином. *Далее для примера используется папка* ``` C:\USERS\<UserName>\PROJECT\<Your Plugins>``` 

## Минимум

В простейшем случае должно быть две папки:

```
C:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      └─ <Your Plugins>
```
## Расширения

В случае использования дополнительных библиотек: 
*Далее для примера используется библиотека SMLIB в папке* `C:\USERS\<UserName>\PROJECT\smLIB` *и библиотека K64T в папке* `C:\USERS\<UserName>\PROJECT\smK64`
	
```
C:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      ├─ <Your Plugins>					  
                      ├─ smLIB 
                      └─ smK64T					  
```
# Требования к файловой структуре плагина

Файловая структура плагина должна повторять [файловую структуру игрового мода](https://github.com/k64t34/SourceModPawnCompilerPluginHelper/wiki/File-structure-of-the-game-mod) и [SourceMod](https://github.com/k64t34/SourceModPawnCompilerPluginHelper/wiki/File-structure-of-the-SourceMod).

Файл с исходным кодом плагина должен находится в папке ```C:\USERS\<UserName>\PROJECT\<Your Plugins>\game\addons\sourcemod\scripting``` 
```sh
C:\USERS\<UserName>\PROJECT\<Your Plugins>
└── game
	├───addons	
	│	└───sourcemod
	│		├───plugins
	│		├───scripting 
	│		│	└───<Your Plugins.sp>
	│		└───translations
	│			├───ar
	│			:
	│			└───zho
	├───cfg
	│   └───sourcemod
	├───custom
	└───download	
		├───materials
		│   └───<Your Plugins>	
		└───sound
			└───<Your Plugins>


```
### Минимальная файловая структура плагина:
C:\USERS\<UserName>\PROJECT\<Your Plugins>\game\addons\sourcemod\scripting
```sh
C:\USERS\<UserName>\PROJECT\<Your Plugins>
└── game
	└───addons	
		└───sourcemod
			└───scripting 
				└───<Your Plugins.sp>
```
# Параметры командой строки SMcompiler.exe

```SMcompiler.exe <path\plugin.sp>```,
	где <path\plugin.sp> - имя файла с исходным кодом. 

3. Конфигурация работы помощника SMcompiler.exe
Файл smcmphlp.ini 

SMcompiler.exe сначала читает файл smcmphlp.ini из той же папки что и он сам, затем из корневой папки проекта плагин. 
Если в разных файлах smcmphlp.ini встречается один и тот же параметр с разными значениями, то параметр перезаписыватся из последнего прочитанного файла.



---

##Changelog 
* Unreleased 

* 1.0.5.3  
-  Autoclose app 
* 1.0.5.0  
 - Added.двойные кавычки в пути -D.  
* 1.0

Use hard datetime format in datetime.inc to prevent locale isses  like "Map_Elections" (╨Я╤В, 15.╨░╨┐╤А.2016 16:00:14) by KOM64T. 
Установлен жесткий формат даты и времени для избежание проблем с форматом локализации.

Add parameter MapReload. If MapReload=true, then server will _restart after plugin copy to server. 

В ini добавлен параметр MapReload. Если MapReload установить в true, то сервер будет перезагржен после копирования плагина на сервер.  

Add show plugin info after restart plugin in server.

* 0.3 1st Realese


##Plans

- [x] Удалять datetime.inc после компиляции
- [ ] Добавить в INI пункт сохранять или удалять .err
- [ ] Добавить фильтр для исключения файлов из копирования на сервер
- [ ] Наладить распознавание абсолютных и относительных путей 
- [ ] Отображать как абсолютные так и относительные пути
- [ ] Получать лог с сервера для слежения за плагинами 
- [ ] Добавить консоль сервера
- [x] При отсутствии действий в окне - закрыть через таймаут
- fix rcon bug
 
https://help.github.com/articles/basic-writing-and-formatting-syntax/
http://keepachangelog.com/ru/
Added для новых функций.
Changed для изменений в существующей функциональности.
Deprecated для функциональности, которая будет удалена в следующих версиях.
Removed для функциональности, которая удалена в этой версии.
Fixed для любых исправлений.
Security 







