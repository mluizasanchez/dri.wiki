# Target Viewer - CutOut e Mosaico

## Definições

### CutOut e Mosaico
A geração de um  _**CutOut**_  permite que o usuário realize sua pesquisa em uma imagem mais reduzida. 

O processo de CutOut gera várias imagens associadas a lista de targets selecionadas. 
* Cada target pode ter zero ou N imagens associadas.
* Para um determinado CutOut essas imagens são apresentadas na forma de _**Mosaico**_. 
* Cada elemento do Mosaico representa o conjunto de imagens associadas a um target.

== Não sei se entendi certo mas achei que isso materializa o que é o CutOut


**O usuário deve selecionar parâmetros para a geração deste arquivo, que são:**

Para gerar um CutOut é selecionada uma lista de targets: esta lista é selecionada de um produto ( um catálogo ‘gerado’) a partir de um filtro aplicado ao produto – se traduz na lista de ra de cada objeto  e na lista de dec de cada objeto que fazem parte do produto sendo visualizado com o filtro aplicado.

Parâmetros da interface com Processar CutOut no servidor:

* 
'ra' : string list of RA positions (REQUIRED)

* 'dec' : string list of DEC positions REQUIRED
*  'job_type': que será 'coadd' or 'single' 
Significa que a criação do CutOut será a partir de imagens coadd ou  single epoch (REQUIRED)
* 'xsize' : xsize of cutout in arcmin, can be single number or list OPTIONAL> (default : 1.0)

* 'ysize' : ysize of cutout in arcmin, can be single number or list OPTIONAL (default : 1.0) 
* 'tag' : Release tag for coadd cutouts jobs OPTIONAL 
* for coadd job_type (default : Y3A1_COADD)
'band' : only for 'single' job_type. 
* List of bands for single epoch exposures 'g,r,i,z,Y' OPTIONAL (default : All bands)

* 'no_blacklist' : only for 'single' job_type. 
* 'true' or 'false' OPTIONAL (default : blacklist is on)
* 'list_only' : if 'true' only generate list of files, not png and no tar.gz file for all content which is much faster OPTIONAL (default : 'false')
* 
'email' : Will send note when job is finished to this email OPTIONAL (default: no email) }
 
TEM MAIS PARÂMETROS QUE NÃO SEI ONDE ESTÃO???


## Observações:
* A geração do arquivo de CutOut se dará com execução em background.
* O usuário que requisitou deverá ser notificado por e-mail do início e do término da execução do processo no servidor. 
* Do email devem constar os parâmetros que foram utilizados para o CutOut.
* O usuário deve poder consultar o andamento do processo de CutOut