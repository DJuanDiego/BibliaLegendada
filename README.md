# BibliaLegendada
==================

<!-- ![alt text](https://github.com/DJuanDiego/BibliaLegendada/blob/master/amostra.png?raw=true) -->
<img src="figures/amostra.avif" width="90%"></img>

Bíblia Livre com adição de 'legendas'. A legenda consiste no uso de cores para melhor ilustração do discurso de cada personagem. 

## Propósito

Auxiliar leitores na compreensão e cultivar ainda mais o interesse pelos diálogos, parábolas e interlocuções presentes no texto bíblico.

## Ferramentas

O texto é formatado utilizando LaTeX (LuaLaTeX) para uma melhor organização e facilidade de execução de um texto tão imenso e detalhado.

Foram utilizados alguns Shell Scripts com expressões regulares para manipulação de caracteres.

## Progresso

### 📖 Livros do Antigo Testamento

<table>
  <tr>
    <!-- Coluna 1 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☑ Gênesis<br>
      ☑ Êxodo<br>
      ☑ Levítico<br>
      ☑ Números<br>
      ☑ Deuteronômio<br>
      ☑ Josué<br>
      ☑ Juízes<br>
      ☑ Rute<br>
      ☑ 1 Samuel<br>
      ☑ 2 Samuel<br>
      ☑ 1 Reis<br>
      ☑ 2 Reis<br>
      ☑ 1 Crônicas
    </td>
    <!-- Coluna 2 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☑ 2 Crônicas<br>
      ☑ Esdras<br>
      ☑ Neemias<br>
      ☑ Ester<br>
      ☐ Jó<br>
      ☐ Salmos<br>
      ☐ Provérbios<br>
      ☐ Eclesiastes<br>
      ☐ Cantares<br>
      ☐ Isaías<br>
      ☐ Jeremias<br>
      ☐ Lamentações<br>
      ☐ Ezequiel
    </td>
    <!-- Coluna 3 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☐ Daniel<br>
      ☐ Oseias<br>
      ☐ Joel<br>
      ☐ Amós<br>
      ☐ Obadias<br>
      ☐ Jonas<br>
      ☐ Miqueias<br>
      ☐ Naum<br>
      ☐ Habacuque<br>
      ☐ Sofonias<br>
      ☐ Ageu<br>
      ☐ Zacarias<br>
      ☐ Malaquias
    </td>
  </tr>
</table>


### 📖 Livros do Novo Testamento

<table>
  <tr>
    <!-- Coluna 1 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☐ Mateus<br>
      ☐ Marcos<br>
      ☐ Lucas<br>
      ☐ João<br>
      ☐ Atos<br>
      ☐ Romanos<br>
      ☐ 1 Coríntios<br>
      ☐ 2 Coríntios<br>
      ☐ Gálatas
    </td>
    <!-- Coluna 2 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☐ Efésios<br>
      ☐ Filipenses<br>
      ☐ Colossenses<br>
      ☐ 1 Tessalonicenses<br>
      ☐ 2 Tessalonicenses<br>
      ☐ 1 Timóteo<br>
      ☐ 2 Timóteo<br>
      ☐ Tito<br>
      ☐ Filémon
    </td>
    <!-- Coluna 3 -->
    <td valign="top" style="white-space: nowrap; padding-right: 20px;">
      ☐ Hebreus<br>
      ☐ Tiago<br>
      ☐ 1 Pedro<br>
      ☐ 2 Pedro<br>
      ☐ 1 João<br>
      ☐ 2 João<br>
      ☐ 3 João<br>
      ☐ Judas<br>
      ☐ Apocalipse
    </td>
  </tr>
</table>

## Versão do Texto Bíblico

Todas as Escrituras em português citadas são da Bíblia Livre (BLIVRE), Copyright © Diego Santos, Mario Sérgio, e Marco Teles, [Bíblia Livre](http://sites.google.com/site/biblialivre/) - fevereiro de 2018. Licença Creative Commons Atribuição 4.0 Brasil [Creative Commons Brasil 4.0](http://creativecommons.org/licenses/by/4.0/br/). Reprodução permitida desde que devidamente mencionados fonte e autores.

Ela tem como base o <i>Textus Receptus</i> no novo testamento. Alguns trechos foram reconstruídos a partir da versão da almeida de 1819.

## Compilação

Todo o projeto foi realizado e compilado com versões do LaTex em máquinas Linux, os comandos abaixo são para esta configuração.

Para gerar os arquivos pdf, logs e demais execute os seguintes comandos após clonar o projeto ou extrair os arquivos compactados:

```sh
$ cd BibliaLegendada/ # Desconsiderar se o terminal já estiver no diretório
$ mkdir output
$ lualatex -interaction=nonstopmode -file-line-error --output-dir=output/ *.tex
```

Após isso os arquivos serão gerados dentro do diretório `output/`.

## Contribuição

Todo o texto bíblico desta versão é LIVRE para uso. **NENHUM VALOR É COBRADO** para uso ou download do texto ou do projeto na íntegra. Assim como ordenado pelo Salvador: 

> [...] recebestes de graça, dai de graça.

> Mateus 10:8

<!--
Existe um desejo de minha parte de criar uma versão impressa junto à uma casa publicadora, sem a necessidade de uma editora. Este passo, no entanto, é custoso e está aquém do orçamento do projeto.
--->

Àqueles que desejarem apoiar o projeto ou abençoar o meu trabalho podem fazê-lo através das plataformas abaixo listadas:

PIX -> [https://deflow.exchange/qr/reservado](https://deflow.exchange/qr/reservado)

Bitcoin -> `bc1qwuxmp9nqutup48tenz3n2qdjk6sjpthew72edt`
<!--- bc1qwuxmp9nqutup48tenz3n2qdjk6sjpthew72edt ---->

LiquidBitcoin -> `lq1qqwrakvcwmqh3jmmt59hq5tq63sr9d0nh36g468hlwvge3a00p39c23a787hqrgu30jqwn2ut6zg8wa5lseayjqhclcekecech`
<!--- lq1qqwrakvcwmqh3jmmt59hq5tq63sr9d0nh36g468hlwvge3a00p39c23a787hqrgu30jqwn2ut6zg8wa5lseayjqhclcekecech ---->
