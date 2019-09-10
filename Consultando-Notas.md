Para Consultar as notas podemos utilizar mais de uma maneira

## Utilizando o número da Nota
Caso você tenha o número da nota basta informar ele como parâmetro para o método 'consutarNota'

```php
$response = $nfSP->consultarNota('00056');
```

## Classe NfSearch
Caso você não tenha o numero da nota, mas tenha alguma outra informação de identificação, é possível utilizar o  NfSearch para realizar a Busca, ele contem os seguintes campos:

   
|          **Propriedade**           |          **Método**         |   **Tipo**   |
|:----------------------------------:|:---------------------------:|:------------:|
|         InscricaoPrestador         |   setInscricaoPrestador()   |      int     |
|              NumeroNfe             |        setNumeroNfe()       |      int     |
|          CodigoVerificacao         |    setCodigoVerificacao()   |    string    |
|              NumeroRPS             |        setNumeroRPS()       |      int     |
|              SerieRPS              |        setSerieRPS()        |    string    |

## Exemplo: Consultando com NfSearch
```php
$search = new NfSearch();
$search->setNumeroRPS('00552585');
$search->setSerieRPS('A');

$response = $nfSP->consultarNota($search);
```

## Exemplo: Consultando Multiplas notas com NfSearch
```php
$response = $nfSP->consultarNota([$search1, $search2, $search3]);
```

