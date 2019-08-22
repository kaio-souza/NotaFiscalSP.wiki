Para Instanciar a classe será necessário o CNPJ do Emissor,Inscrição Municipal, um certificado digital e a senha do mesmo

```php
  // Instanciando a Classe
  $nfSP = new NotaFiscal([
      'cnpj' => '00000000000000',
      'im' => '123123',
      'certificate' => 'path/to/certificate.pfx',
      'certificatePass' => '000000'
  ]);
```

 Apesar de ser exigida a Inscrição Municipal para fazer várias requests, o mesmo pode ser omitido na hora de instanciar a classe e a lib ira fazer uma request e obter o numero fazendo uma requisição na API através do método **_cnpjInformation()_**.

```php
  // Instanciando a Classe sem a Inscrição municipal
  $nfSP = new NotaFiscal([
      'cnpj' => '00000000000000',
      'certificate' => 'path/to/certificate.pfx',
      'certificatePass' => '000000'
  ]);
```