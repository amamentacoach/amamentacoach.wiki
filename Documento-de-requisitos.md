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

## Lista de requisitos

A lista de requisitos a seguir foi elaborada pela própria Gabriela. A numeração dos requisitos está adequada, e cada requisito está mapeado 1:1 com alguma funcionalidade de interface do app móvel. A anotação de prioridades original usava cores, mas traduzi em anotação, para compatibilizar com essa wiki. Considere que as prioridades fazem efeito em cascata, pelo sistema de numeração de requisitos.

Segue a lista na íntegra.

    1. [ALTA] Apresentação inicial. (texto em carrossel)	
    2. [ALTA] Cadastro – form simples (incluir email e senha – nao tem no layout)	
    3. [ALTA] Login 
    4. [ALTA] Primeiro login – Enquete (form simples) 

    5. [ALTA] Home (início) – texto, imagem, menu inferior, navbar lateral. 
        5.1. Fique à vontade, a casa é sua – Listar vídeos 
            5.1.1.  Player de vídeo do YouTube 

        5.2. Passo a Passo para Amamentar o Prematuro – Submenu 
            5.2.1.  Parto prematuro: Nao era isso que eu esperava. 
                5.2.1.1. carrossel com imagens e texto 
                5.2.1.2. Ultimo slide do carrossel: Imagens, texto, Youtube viewer, navegação para enquete, navegação para infográfico 
                    5.2.1.2.1. [MÉDIA] Enquete: Amamentar um prematuro – form simples 
                        5.2.1.2.1.1. [BAIXA] Apresentação de resultado da enquete - gráfico pizza + navegação para home e para página ‘Motivação para amamentar’ (5.2.3) 
                    5.2.1.2.2. [MÉDIA] Infográfico ‘Vantagens da Amamentação’ – Imagem com zoom (ou talvez, apresentar cortes da imagem em carrossel) 
            5.2.2.  Muito prazer, eu sou o prematuro. – Imagens, texto, navegação para outras telas e link c/ vídeo do YouTube. 
            5.2.3.  [BAIXA] Minha maior motivação para amamentar. – Upload de imagem, crop em moldura, visual fx 
            5.2.4.  [MÉDIA] Um período de luta, toda uma vida de resultados. – Infografico (imagem unica com zoom, ou entao cortar a imagem em várias e apresentar em carrossel)

        5.3. [MÉDIA] O que você precisa saber sobre a ordenha – submenu 
            5.3.1.  Por que fazer? – Carrosel de imagens + link p/ infográfico
            5.3.2.  Como fazer ? – Carrosel de imagens + reprodução de áudio (qual áudio?) 
            5.3.3.  Quando fazer ? – Exibir animação gif + texto 
            5.3.4.  Por quanto tempo fazer ? Exibição de imagens e textos listados + navegação para ‘Diário’

        5.4. Diário
            5.4.1.  Push notification de lembrete diário caso o usuario nao tenha acessado esta pagina em 21 horas. Texto do push: "Lembrete: Você ainda não alimentou o seu Diário hoje! Que tal investir um tempinho nisso? Por você mesma, e pelo seu bebê ;)" 
            5.4.2.  Exibição de tooltip caso seja a primeira vez que o usuario acessa o diario: exibição de texto com botão ‘próximo’, até chegar na ultima mensagem ‘Vamos comecar?’ – exibir botão com texto ‘Vamos!’ nesta última. 
            5.4.3.  Checar se usuario é do tipo ‘Alojamento’ ou ‘UTIN & UCIN’ e exibir form de acordo com perfil do usuário. 
                5.4.3.1. Form Alojamento (parte 1) – Form com check-boxes. Validação do form deve alterar cor da fonte e exibir tooltip de acordo com opções marcadas. Exibir data atual e salvar dados por data
                5.4.3.2. Form UTIN / UCIN (parte 1): Form com check-boxes. Validação do form deve alterar cor da fonte e exibir tooltip de acordo com opções marcadas. Exibir data atual e salvar dados por data (reuso)
                5.4.3.3. Metas Alojamento (parte 2) – Exibir imagem aleatória entre pool de imagens na transição para esta tela.  Após transição, exibir form com lista de opções com check-boxes. Exibir data atual e salvar dados por data. 
                5.4.3.4. Metas UTIN / UCIN (parte 2) – Exibir imagem aleatória entre pool de imagens na transição para esta tela. Após transição, exibir form com lista de opções com check-boxes. Exibir data atual e salvar dados por data (reuso)
                5.4.3.5. Ordenhas (parte 3) – Apesar de ser uma sequencia das partes 1 e 2, tratar como form individual, pois também poderá ser acessado diretamente por atalho no menu
                    5.4.3.5.1. Preencher form com informações salvas anteriormente e continuar do horario que ainda nao foi preenchido. Permitir editar horarios anteriores
                    5.4.3.5.2. Mesmo form para usuarios do tipo ‘Alojamento’ e ‘UTIN/UCIN’ (reuso)
                5.4.3.6. Form Rede de apoio (parte 4) – Form simples com check-boxes. Exibir data atual e salvar dados por data. Mesmo form para usuários do tipo ‘Alojamento’ e ‘UTIN/UCIN’ (reuso)

        5.5. [MÉDIA] Mensagens
            5.5.1.  Listar depoimentos de usuarios. (Listar imagem da pessoa que deu o depoimento + texto do depoimento e data em carrossel (um depoimento por vez), ordenado por mais recente até mais antigo – inserir paginação) (ps.: possível retirar os post-its daqui para reduzir a complexidade)
            5.5.2.  Exibir tooltip com texto explicativo no primeiro acesso às mensagens

        5.6. Emoções e Amamentação – Imagem + submenu com links de vídeos do YouTube (de preferencia exibir videos em viewport dentro do App), link para atividade orientada (Cards com Frases das Expectativas) e link para ‘Caixinha da Distração’
            5.6.1.  [BAIXA] Caixinha da Distração – Exibir imagem de caixa com texto dentro + imagens de baloes de pensamento com links externos dentro

        ~~5.7. [MÉDIA] Jogos
            ~~5.7.1.  Game ‘Faxina da Mente’ 
                ~~5.7.1.1. Exibir textos de ‘Introdução/Tutorial’
                ~~5.7.1.2. Tela 1 – Exibir imagem fixa de background +  animação de imagens se movendo na frente (emoticons). Transição automatica para tela 2 após animação finalizar
                ~~5.7.1.3. Tela 2 – Animações de zoom, aparecer/desaparecer textos
                ~~5.7.1.4. Interação – Ao clicar e arrastar, o objeto (vassoura) deve seguir as coordenadas do touch. Ao tocar no box de colisão das mensagens exibidas, alterar coordenadas das mensagens junto com ou touch. Ao colidir com ‘Lixo’, checar qual é o tipo de mensagem que está sendo carragada – se for uma mensagem ‘positiva’, executar som de ‘erro’ e reposicionar mensagem no local original. Se for uma mensagem ‘negativa’, executar som de aplausos e deletar a mensagem
                ~~5.7.1.5. Ao deletar a última mensagem negativa, o usuário vence o jogo. Exibir animação de vitória

        5.8. [BAIXA] Mais Informações – Sub-menu 
            5.8.1.  Como meu leite é produzido? – Texto + GIFs (incluir fonte/referência dos GIFs) 
            5.8.2.  Benefícios do Canguru. – Listar links para vídeos do YouTube (preferencialmente abrir videos em viewport dentro do App) 
            5.8.3.  [ALTA] Você sabe o que é Resiliência? – Link para vídeo do YouTube (preferencialmente abrir videos em viewport dentro do App)
                5.8.3.1. Exibir carrossel de imagens + texto abaixo do vídeo (considerar fazer isso ao invés de mudar para carrossel após termino do video, pois adicionaria mais complexidade checar pelo momento do término do vídeo)
                5.8.3.2. Links na imagem com navegação condicional – Navegar para forms do Diario caso usuario ainda nao tenha acessado o diario no dia, navegar para outros locais caso contrario (ver slide 54)
            5.8.4.  [MÉDIA] Participação do Pai.
                5.8.4.1. Tela 1: Exibição de texto, imagem de brackground, tooltip + opção de upload de imagem
                5.8.4.2. Tela 2: Exibição de texto com animação e imagem de background

        5.9. [BAIXA] Atividade Orientada (definir onde estará o atalho que leva à esta tela)
            5.9.1.  Listar textos em duas colunas (uma à esquerda e outra à direita), com botão ‘trocar’ em uma coluna do meio. Ao clicar no botão ‘trocar’, alternar textos das colunas da esquerda e direita de posição na respectiva linha
            5.9.2.  Ao finalizar, redirecionar para o Espelho.

        5.10. [BAIXA] Espelho 
            5.10.1. Exibir texto de introdução
            5.10.2. Opção 1: Utilizar Realidade Aumentada para abrir a câmera e sobrepor a imagem com a moldura do espelho. Permitir tirar foto na moldura, e se possível, adicionar filtros
            5.10.3. Opção 2: Fazer upload de foto do celular e exibir a foto atrás da moldura do espelho
            5.10.4. Navegação condicional para menu inicial ou forms do diário caso o usuario nao tenha acessado o diario no dia
            5.10.5. Navegação para Escala + lógica de comparação de resultado da escala atual com anterior


## Análise dos requisitos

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