[ElasticSearch](https://www.elastic.co/) is the [Wayta](http://wayta.scielo.org/)'s original search engine, with configs at [loaddata.py](https://github.com/scieloorg/wayta/blob/master/processing/loaddata.py), [setup.py](https://github.com/scieloorg/wayta/blob/master/setup.py),  [config.ini](https://github.com/scieloorg/wayta/blob/master/config.ini.template) and  [__init__.py](https://github.com/scieloorg/wayta/blob/master/wayta/__init__.py).

Discussed "looking for" cases:

1. "usp", "uspi", "uspii".

  1.1. "usp". Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=USP) with your `SELECT find('{"qs":"USP","ns_basemask":"wayta-pt"}'::jsonb)`

  1.2.  "uspi". Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=uspi) with your `SELECT find('{"qs":"uspi","ns_basemask":"wayta-pt"}'::jsonb)`

  1.3. "uspii". Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=uspii) with your `SELECT find('{"qs":"uspii","ns_basemask":"wayta-pt"}'::jsonb)`

2. "universidade paulo". Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=universidade+paulo) with your `SELECT find('{"qs":"universidade paulo","ns_basemask":"wayta-pt"}'::jsonb)`  

3.  "fapesp".  Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=fapesp) with your `SELECT find('{"qs":"fapesp","ns_basemask":"wayta-pt"}'::jsonb)`  

4. "cnpq". Compare [wayta result](http://wayta.scielo.org/api/v1/institution?q=cnpq) with your `SELECT find('{"qs":"cnpq","ns_basemask":"wayta-pt"}'::jsonb)`  


