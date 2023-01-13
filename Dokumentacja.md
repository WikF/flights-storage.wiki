# flights-storage
Projekt powstał w języku Python (referencja z dokumentacji na samym dole). 
1. Baza danych:
    - Użyta w projekcie baza danych to Postgres. [Opis bazy z dokumentacji znajduję się na samym dole]. 
    - Schemat bazy danych jesy skonfigurowany w kodzie [link](https://github.com/WikF/flights-storage/blob/main/db_utils/create_tables.py) i odpalany za pomocą klienta posgtresql w pythonie. 
2. Źródła danych (API)
API dla statusów lotów: 
Źródłem danych jest API KLM flights API [link](https://developer.airfranceklm.com/documentations/api/A000042). 
Dane z API pobierane są korzystając z biblioteki requests. [Opis na samym dole].
Przykładowadowe zapytanie: 
`curl -X GET "https://api.airfranceklm.com/opendata/flightstatus?startRange=2023-01-13T17:51:15Z&endRange=2023-01-20T17:51:18Z" -H "Accept-Language:en-GB" -H "Accept:application/hal+json" -H "Api-Key:****"`

API pogodowe:
W celu pobrania danych historyczny użyłem API weather bit, które pozwala pobrać pogodę dla danej lokalizacji w określonym czasie [link](https://www.weatherbit.io/api/weather-history-hourly)
W celu pobrania danych bieżących zdywersyfikowałem źródła dancyh ze względu na limity zapytań do API. 
Korzystam z weatherbit [link](https://weather.visualcrossing.com/)

3. Skrypty do pobrania danych. 
-   Aby pobrać dane pogodowe dla poszczególnych lotów stworzyłem pośrednią tabele w bazie danych która zawiera pogodę tylko dla danej lokalizacji oraz godziny. 
Pobieranie danych pogodowych do bazy odbywa się przy użyciu funkcji z modułu weather_utils.py https://github.com/WikF/flights-storage/blob/main/weather_utils.py

5. ML model - model uczenia maszynowego, przyjmujący za parametry dane lotnicze i dane pogodowe i zwracający status lotu.
Model został zbudowany przy użyciu PostgresML, rozszerzenia bazy danych postgres zbudowanego z użyciem języka Rust. Pozwala on tworzenie oraz trenowanie modeli uczenia maszynowego korzystając z języka SQL. Transformacje danych oraz model jest trenowany tutaj: https://github.com/WikF/flights-storage/blob/main/db_utils/model.py





**Technology used in the project:**

**Python** 
[What is Python?](https://docs.python.org/3/faq/general.html#id4)
Python is an interpreted, interactive, object-oriented programming language. It incorporates modules, exceptions, dynamic typing, very high level dynamic data types, and classes. It supports multiple programming paradigms beyond object-oriented programming, such as procedural and functional programming. Python combines remarkable power with very clear syntax. It has interfaces to many system calls and libraries, as well as to various window systems, and is extensible in C or C++. It is also usable as an extension language for applications that need a programmable interface. Finally, Python is portable: it runs on many Unix variants including Linux and macOS, and on Windows.

To find out more, start with [The Python Tutorial](https://docs.python.org/3/tutorial/index.html#tutorial-index). The [Beginner’s Guide to Python](https://wiki.python.org/moin/BeginnersGuide) links to other introductory tutorials and resources for learning Python.

**psycopg2**

roject description
Psycopg is the most popular PostgreSQL database adapter for the Python programming language. Its main features are the complete implementation of the Python DB API 2.0 specification and the thread safety (several threads can share the same connection). It was designed for heavily multi-threaded applications that create and destroy lots of cursors and make a large number of concurrent “INSERT”s or “UPDATE”s.

Psycopg 2 is mostly implemented in C as a libpq wrapper, resulting in being both efficient and secure. It features client-side and server-side cursors, asynchronous communication and notifications, “COPY TO/COPY FROM” support. Many Python types are supported out-of-the-box and adapted to matching PostgreSQL data types; adaptation can be extended and customized thanks to a flexible objects adaptation system.

Psycopg 2 is both Unicode and Python 3 friendly.

**PostgresML**

PostgresML is an end-to-end machine learning system. It enables you to train models and make online predictions using only SQL, without your data ever leaving your favorite database.

**requests library**

Requests is a HTTP library for the Python programming language. The goal of the project is to make HTTP requests simpler and more human-friendly. The current version is 2.28.0. Requests is released under the Apache License 2.0. Requests is one of the most popular Python libraries that is not included with Python.

**PostgreSQL**
PostgreSQL, also known as Postgres, is a free and open-source relational database management system emphasizing extensibility and SQL compliance. It was originally named POSTGRES, referring to its origins as a successor to the Ingres database developed at the University of California, Berkeley. [Wikipedia](https://en.wikipedia.org/wiki/PostgreSQL)

Funkcjonalności: 

Flight fetcher
Moduł korzystający z biblioteki requests, który pobiera z API KLM 
Weather fetcher
Saving to db
Training model
