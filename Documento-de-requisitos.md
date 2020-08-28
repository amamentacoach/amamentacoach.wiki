# Documento de Requisitos
  <h4>
    <ul>
    <a href="#funcionalidades"><li>Funcionalidades</li></a> 
    <a href="#diagrama-de-casos-de-uso"><li>Diagrama de casos de uso</li></a>
    <a href="#diagrama-de-entidade-e-relacionamento"><li>Diagrama de entidade e relacionamento</li></a>
    <a href="#tecnologias-envolvidas-no-desenvolvimento"><li>Tecnologias envolvidas no desenvolvimento</li></a>
    <a href="#tecnologias-de-plataforma-do-sistema"><li>Tecnologias de plataforma do sistema</li></a>
    </ul>
  </h4>

### Funcionalidades
1. Registrar dados das mães
1. Registrar questionário inicial
1. Registrar questionário de escala
1. Enviar mensagens
1. Exibir mensagens
1. Registrar ordenhas
1. Upload de foto do bebê
1. Upload de foto de momento com o pai
1. Exibir enquetes
1. Registrar enquetes
1. Exibir motivações
1. Exibir perguntas do diário
1. Registrar perguntas do diário

### Diagrama de casos de uso
![dcu](https://i.imgur.com/q3hxaEw.png)

### Diagrama de entidade e relacionamento
![der](https://i.imgur.com/gBZzFih.png)

### Tecnologias envolvidas no desenvolvimento
Para o desenvolvimento do **banco de dados** o sistema gerenciador de banco de dados utilizado será o **PostgreSQL** que é OpenSource.

No **backend** utilizaremos **Typescript** englobado ao **Node.js** juntamente com os frameworks **Express** e **Knex.js**. O **Express** é um framework para aplicações web para **Node.js**, lançado como software livre e de código aberto sob a Licença MIT. É feito para otimizar a construção de aplicações web e API's. O **Knex.js** é um query builder para **Node.js** que é capaz de se conectar com o **PostgreSQL** e facilitar a manipulação do banco de dados.

No **aplicativo mobile** será utilizado o **React Native** que é uma biblioteca **Javascript** criada pelo Facebook. É usada para desenvolver aplicativos para os sistemas **Android** e **IOS** de forma nativa sendo necessário o desenvolvimento de um único codigo para as duas plataformas.

### Tecnologias de plataforma do sistema

O **banco de dados** e o **backend** em fase de desenvolvimento serão hospedados na plataforma [Heroku](www.hereoku.com) de forma gratuita. Já na fase de produção serão hospedados nos servidores da Universidade Estadual de Londrina (UEL).

O **aplicativo mobile** em fase de produção será compilado para **Android** e disponibilizado na loja virtual **Google Play** gratuitamente.