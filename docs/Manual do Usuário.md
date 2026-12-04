# WordHunt: Manual do Usuário
Projeto da disciplina **Projeto e Construção de Sistemas** (CEFET/RJ).
Equipe: Clara Ribeiro Barreto, Julia Iacovellis Pinho e Kaio da Silva dos Santos.

## Status do projeto

O WordHunt está com os dois lados funcionando de ponta a ponta. O **lado do professor** (criar, editar, excluir, visualizar e jogar para testar) e o **lado do aluno** (achar um jogo, jogar, pontuar e consultar perfil e histórico) estão disponíveis, e o acesso é feito pela **plataforma Lúdica**. Duas coisas ainda não existem: o **modo aleatório** (RN05) e o **envio real da pontuação para a Lúdica**, que já está preparado no sistema mas ainda não foi ativado. Este manual separa o que já funciona do que ainda não.

# Manual do Usuário

## 1. O que é

O WordHunt é um caça-palavras educativo. O professor monta o jogo com **dicas** e **respostas** (uma palavra cada) e o sistema espalha as respostas numa grade. A proposta é o aluno achar as palavras e ligar cada uma à pergunta certa.

| Perfil | O que pode fazer |
|---|---|
| **Professor** | Criar, editar, excluir e visualizar caça-palavras; definir disciplina, assunto e dificuldade; importar as palavras de um arquivo .txt; ver o código de cada jogo para divulgar aos alunos; jogar pra testar; ajustar os sons e ver os créditos |
| **Aluno** | Filtrar e selecionar jogos (ou digitar o código do jogo), jogar, pontuar e consultar perfil e histórico; ajustar os sons e ver os créditos |

> Obs: As partidas do professor são só de teste: não contam pontos de aluno nem vão para a Lúdica.

## 2. Como acessar

O acesso é feito pela plataforma **Lúdica**. Ela abre o WordHunt já com os dados do usuário (nome, e-mail, perfil, data e uma hash de segurança). O sistema confere a hash e entra direto no **Painel do Professor** ou no **Painel do Aluno**, de acordo com o perfil que a Lúdica informou. Não existe mais a tela de escolher usuários de teste.

Se a hash não for aceita, aparece a janela **Acesso negado** ("Falha na autenticação com a plataforma Lúdica."). Se o endereço for aberto sem os dados da Lúdica (e sem nenhum usuário autenticado antes), aparece a janela **Aguardando autenticação Lúdica**. Para testar sem a Lúdica, veja o Manual do Desenvolvedor (seção 4).

## 3. Guia do Professor

O **Painel do Professor** tem: **Visualizar Meus Caça-Palavras**, **Criar Novo Caça-Palavras**, **Configurações** e **Créditos**.

### Criar um caça-palavras (4 passos, com barra de progresso)

1. **Disciplina:** digite ou escolha uma sugestão (ao clicar numa sugestão, o sistema já avança). Se digitar uma que já existe mudando só maiúsculas/minúsculas, o sistema usa a já cadastrada, pra não duplicar.
2. **Assunto:** mesma ideia, com sugestões dos assuntos daquela disciplina.
3. **Dificuldade:** Fácil, Médio ou Difícil (tabela abaixo).
4. **Palavras e dicas:** escreva a dica, escreva a resposta e clique em **Adicionar Par (OK)**. O contador mostra quantos pares você já tem. Use o símbolo de caneta para editar um par (depois **Salvar Alteração** ou **Cancelar edição**) e **X** para remover. Com pelo menos 10 pares, clique em **Salvar Jogo!**.

**Importar de um arquivo .txt (passo 4).** Em vez de digitar um por um, clique em **Importar arquivo .txt**. O arquivo deve ter um par por linha, no formato `Dica;Resposta`. Exemplo: `Maior planeta do sistema solar;Júpiter`. O sistema avisa quantos pares foram inseridos e quantos foram ignorados (formato errado, resposta inválida ou limite da dificuldade atingido). O sinal **?** ao lado do botão mostra esse formato na tela.

**Regras da resposta:** uma palavra só, sem espaços; só letras (sem números ou símbolos); acentos aceitos (na grade aparecem sem acento, ex.: "Xícara" vira XICARA). No máximo 15 letras.

| Dificuldade | Grade (linhas x colunas) | Máx. palavras | Direções |
|---|---|---|---|
| Fácil | 15 x 17 | 15 | Direita e para baixo |
| Médio | 15 x 21 | 20 | 8 direções (diagonais e de trás pra frente) |
| Difícil | 15 x 25 | 25 | 8 direções |

O mínimo é **10 palavras** em todos os níveis. Você não escolhe onde cada palavra fica, a grade é automática. Se você trocar para uma dificuldade que permite menos palavras do que as que já cadastrou, o sistema avisa quantas precisam ser removidas.

### Código do jogo

Ao salvar, o sistema cria um **código de 6 caracteres** para o jogo (letras e números, sem as letras I, L, O e sem os números 0 e 1, pra não confundir na hora de digitar). Ele aparece na tela depois de salvar, na tela de visualizar e na lista **Meus Caça-Palavras**, junto de um botão **Copiar**. É esse código que o professor divulga pros alunos acharem o jogo. O código **não muda** quando o jogo é editado.

### Visualizar

Depois de salvar (ou ao clicar em **Visualizar** num jogo da lista) aparecem as **dicas numeradas** à esquerda e a **grade** à direita, e o código do jogo no alto. O botão **Mostrar respostas na grade** pinta cada resposta de uma cor (a mesma cor aparece ao lado da dica). Só clicar de novo para ocultar.

### Jogar para testar

O botão **Jogar este caça-palavras** (na visualização) e o botão **Jogar** (na lista) abrem o jogo no **modo teste**: a tela mostra o selo **MODO TESTE** e o contador de palavras encontradas, mas **sem pontuação**, e nada é salvo nem enviado à Lúdica. A forma de jogar é a mesma do aluno (veja a seção 4). O botão passa a se chamar **Reiniciar jogo**.

### Meus caça-palavras

Lista os jogos que você criou (mais novos primeiro). Cada jogo mostra disciplina, assunto, dificuldade e o código. Em cada um:

- **Visualizar:** abre o preview.
- **Jogar:** abre o jogo no modo teste.
- **Editar:** abre os passos já preenchidos. Ao salvar, a grade é gerada de novo (as palavras mudam de lugar, mas o código continua o mesmo).
- **Excluir:** pede confirmação e apaga o jogo e o histórico dele (as partidas dos alunos nesse jogo). Não dá pra desfazer.

### Configurações e Créditos

Em **Configurações** dá pra ligar ou desligar os **efeitos sonoros**, ajustar o **volume** e testar o som de acerto e o de erro. Essas configurações ficam salvas no navegador. **Créditos** mostra a descrição do projeto, a equipe e o professor da disciplina.

### Mensagens de erro

| Mensagem | O que fazer |
|---|---|
| "Por favor, preencha a disciplina/o assunto." | Preencher o campo |
| "Preencha dica e resposta. A resposta deve ser uma palavra única sem espaços." | Faltou dica/resposta, ou a resposta tem espaço |
| "A resposta deve ter apenas letras…" / "…no máximo 15 letras." | Tirar números e símbolos / usar palavra menor |
| "Máximo de X palavras atingido…" / "O nível Y permite no máximo X palavras…" | Remover pares ou mudar a dificuldade |
| "O sistema exige no mínimo 10 palavras cadastradas!" | Cadastrar mais pares |
| Janela "Erro ao salvar": "Não coube na grade…" | Remover ou encurtar alguma palavra |
| Janela "Erro ao salvar": "…Verifique se o assunto já existe para esta disciplina." | Provavelmente já existe um jogo com a mesma disciplina, assunto e dificuldade. Tem que mudar um dos três |

## 4. Guia do Aluno

O **Painel do Aluno** tem: **Jogar**, **Perfil e Histórico**, **Configurações** e **Créditos**.

### Escolher um jogo

Em **Jogar** abre a tela **Escolha um Caça-Palavras**. Há duas formas de achar o jogo:

- **Filtros:** Professor, Disciplina, Assunto e Dificuldade. Cada lista só mostra as opções que combinam com o que você já escolheu nos outros filtros, então não tem como montar uma combinação sem jogo. A tela mostra quantos caça-palavras foram encontrados e o botão **Limpar filtros** volta tudo pra "Todos".
- **Código do jogo:** digite o código que o professor divulgou e aperte Enter (ou clique na lupa). O campo aceita só letras e números, em maiúsculas (dá pra colar o código com hífen). A busca por código ignora os filtros. Se não existir jogo com aquele código, o sistema avisa para conferir o que foi digitado.

Cada jogo da lista mostra "disciplina · assunto" e "professor · dificuldade · quantidade de palavras", com o botão **Jogar**.

### Jogar

A tela mostra as **dicas** numeradas à esquerda, a **grade** à direita e uma barra com o selo **VALENDO PONTOS**, as palavras encontradas, a pontuação e mensagens do jogo. Para marcar uma palavra:

1. Clique em uma **dica** da lista.
2. Na grade, **arraste** do mouse da primeira à última letra da resposta. A seleção encaixa em uma das 8 direções.
3. Ao soltar, aparece um balão com **✔** e **✖** perto da última letra. Clique em ✔ (ou aperte Enter) para confirmar, ou em ✖ (ou Esc) para cancelar.

Se as letras selecionadas formam a resposta da dica escolhida (também vale de trás pra frente), a palavra fica colorida na grade, a dica é marcada como achada, toca o som de acerto e você ganha pontos. Senão, a seleção é marcada como errada por um instante, toca o som de erro e você perde pontos. Se você confirmar sem ter escolhido uma dica, o sistema só avisa para escolher uma dica antes (sem perder pontos).

| Situação | Pontos |
|---|---|
| Palavra certa ligada à dica certa | +5 |
| Palavra errada ou ligada à dica errada | −5 |

A pontuação pode ficar negativa. As respostas não aparecem na grade para o aluno. O botão **Reiniciar jogo** zera a partida, e antes pede confirmação se você já tiver começado.

Quando todas as palavras são encontradas, a partida é **salva automaticamente no histórico** e aparece a janela **Partida concluída!** com a pontuação final e o botão **Ver histórico**. Se não for possível salvar, o sistema oferece **Tentar de novo**. Uma partida que não foi terminada não é salva.

### Perfil e Histórico

Mostra o **Perfil** (nome, e-mail, partidas concluídas e melhor pontuação) e o **Histórico de partidas**, da mais recente para a mais antiga. Cada partida mostra disciplina, assunto, professor, dificuldade, quantidade de palavras, data e hora e os pontos. Se você ainda não terminou nenhuma, aparece "Você ainda não concluiu nenhuma partida.".

### Configurações e Créditos

Funcionam igual aos do professor (seção 3).

### Mensagens do jogo

| Mensagem | O que significa |
|---|---|
| "Digite o código do jogo." | Faltou digitar o código antes de buscar |
| "Nenhum caça-palavras com o código X. Confira se digitou certo." | Não existe jogo com esse código |
| "Nenhum caça-palavras com esses filtros." | Nenhum jogo combina com os filtros escolhidos |
| "Selecione uma dica na lista à esquerda antes de confirmar!" | Clique numa dica antes de confirmar a seleção |
| "Palavra incorreta ou associada à dica errada. Tente de novo." | A seleção não é a resposta da dica escolhida (−5) |
| "Reiniciar partida?" | Reiniciar descarta a partida em andamento e a pontuação |
| "Não foi possível salvar a partida" / "Partida não salva" | Não deu pra gravar a partida no histórico; use **Tentar de novo** |

### O que ainda não existe

- **Modo aleatório** (RN05): o aluno ainda não pode pedir que o sistema escolha um caça-palavras sozinho.
- **Envio da pontuação à Lúdica:** ao fim da partida o sistema monta a pontuação com a hash de segurança, mas o envio ainda não está ativo (falta o endereço da API da Lúdica). A pontuação já fica guardada no histórico do WordHunt.

## 5. Regras de negócio

Os identificadores abaixo seguem o documento de Regras de Negócio (RN01 a RN13).

| ID | Regra | Situação |
|---|---|---|
| RN01 | Perfis Professor e Aluno; o acesso era temporário por seleção de usuários fictícios até integrar com a Lúdica | Implementado: o acesso agora vem da Lúdica (com validação de hash) e a seleção de usuários fictícios foi retirada |
| RN02 | Aluno só pontua se achar a palavra **e** ligar à dica correta; associação errada tira pontos | Implementado (+5 e −5) |
| RN03 | Grade gerada automaticamente, com letras aleatórias nos espaços vazios | Implementado |
| RN04 | Professor define disciplina, assunto, dificuldade, dicas e palavras | Implementado |
| RN05 | Aluno filtra por professor, disciplina e assunto; existe modo aleatório | Parcial: os filtros funcionam (e também por dificuldade e pelo código do jogo); o modo aleatório não está implementado |
| RN06 | Pontuação de cada partida é guardada; aluno vê perfil e histórico | Implementado |
| RN07 | Não pode haver disciplinas nem assuntos com nome igual | Implementado na tela (ignora maiúsculas/minúsculas) |
| RN08 | No fácil, sem palavras na diagonal ou de trás pra frente | Implementado |
| RN09 | Mínimo de 10 e máximo de 25 palavras | Implementado, com o máximo variando por nível (15, 20 ou 25) |
| RN10 | Fácil: grade 15x17 e no máximo 15 palavras | Implementado |
| RN11 | Médio: grade 15x21 e no máximo 20 palavras | Implementado |
| RN12 | Difícil: grade 15x25 e no máximo 25 palavras | Implementado |
| RN13 | Máximo de 15 letras por palavra | Implementado |

**Casos de uso:** UC-01 Manter Caça-Palavras e UC-02 Visualizar Meus Caça-Palavras (Professor), e UC-03 Selecionar Jogo, UC-04 Jogar Caça-Palavras e UC-05 Visualizar Perfil e Histórico (Aluno), estão todos disponíveis. A exceção é a extensão "Modo aleatório" do UC-03, que ainda não existe.
