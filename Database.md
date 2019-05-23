# Database
## Tables
### foreign_exchange
| Nama Field       | Tipe Data           | Keterangan|
| ------------- |:-------------:| -----:|
| **id(PK)**   | VARCHAR(255) | primary key sebagai unique indentifier |
| date    | Date     |  tanggal exchanges-rates |
| mark_for_delete |  Boolean    |    status keberadaan data, true berarti data dihapus dan tidak akan ditampilkan|

### exchange_rate
| Nama Field       | Tipe Data           | Keterangan|
| ------------- |:-------------:| -----:|
| **id(PK)**   | VARCHAR(255) | primary key sebagai unique indentifier |
| **parent(FK)**   | VARCHAR(255)     |  foreign key mereferensi foreign_exchange.id |
| mark_for_delete |  Boolean    |    status keberadaan data, true berarti data dihapus dan tidak akan ditampilkan|
|exchanges_from|VARCHAR(255)|Mata uang yang ingin ditukarkan|
|exchanges_to|VARCHAR(255)|Mata uang yang ingin didapatkan|
|rates|double precision|nilai kurs pertukaran|


## Database Creation Query  

CREATE TABLE public.foreign_exchange  
(  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id character varying,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date date[],  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mark_for_delete boolean,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (id)  
)  

CREATE TABLE public.exchange_rate  
(  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id character varying,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mark_for_delete boolean,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exchange_from character varying,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exchange_to character varying,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rate double precision,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent character varying,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (id),  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (parent)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES public.foreign_exchange (id) MATCH SIMPLE  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ON UPDATE NO ACTION  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ON DELETE NO ACTION  
)  