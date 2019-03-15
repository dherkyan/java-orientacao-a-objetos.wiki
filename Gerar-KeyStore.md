
Abra o cmd sigua até o ditetorio `Meus Documentos`

 digite o seguinte comando:

`keytool -keystore nome_keystore -genkey -alias nome_alias`

```bash
keytool -keystore bank_keystore -genkey -alias app_bank

Informe a senha da área de armazenamento de chaves:
Informe novamente a nova senha:

Qual é o seu nome e o seu sobrenome?
  [Unknown]:  bank.com

Qual é o nome da sua unidade organizacional?
  [Unknown]:  development

Qual é o nome da sua empresa?
  [Unknown]:  Bank SA

Qual é o nome da sua Cidade ou Localidade?
  [Unknown]:  Cuiaba

Qual é o nome do seu Estado ou Município?
  [Unknown]:  MT

Quais são as duas letras do código do país desta unidade?
  [Unknown]:  BR

CN=bank.com, OU=development, O=Bank SA, L=Cuiaba, ST=MT, C=BR Está correto?
  [não]:  sim

Informar a senha da chave de <app_bank>
        (RETURN se for igual à senha da área do armazenamento de chaves):

Informe novamente a nova senha:

```
