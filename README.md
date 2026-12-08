# Atividade 2: Teste Automatizado no Navegador

- **Dupla:** Jhannyfer Sweyvezes Rodrigues Biângulo e Rafael de Souza Teixeira
- **Usuários do GitHub:** @jhannyfer e @RafaelTeixeira1
- **Curso:** Bacharelado em Sistemas de Informação, 8º período
- **Disciplina:** Teste de Software
- **Ferramenta:** Gravador (Recorder) do Google Chrome, versão 158.0.8127.107, no AcerOS 25.04 (Linux)
- **Sistema testado:** SauceDemo (https://www.saucedemo.com/)
- **Data da execução:** 07/12/2026

## Classificação do teste
| Critério | Rótulo | Justificativa |
| --- | --- | --- |
| Nível | Sistema | Cada teste usa a loja inteira pelo navegador, do login ao resultado, como um cliente usaria. |
| Objetivo | Funcional | Verifica se login, carrinho e finalização da compra fazem o que deveriam. |
| Visão do código | Caixa-preta | Usamos só as telas da loja; o código do SauceDemo não foi visto. |
| Execução | Dinâmico | A loja é executada de verdade a cada reprodução. |
| Modo | Automatizado | O Gravador do Chrome executa os passos e confere a verificação sozinho. |
| Motivo | Teste novo e regressão | Primeiro criamos os testes; depois os repetimos com o problem_user para ver se algo quebrava. |

Em uma frase: teste automatizado, funcional, dinâmico, de caixa-preta, no nível de sistema (de ponta a ponta, ou E2E).

## Testes automatizados
| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo |
| --- | --- | --- | --- |
| TA-01 | Entra com standard_user e secret_sauce | O título Products aparece na página de produtos | gravacoes/ta-01.json |
| TA-02 | Tenta entrar com standard_user e senha_errada | A mensagem de erro aparece na tela de login | gravacoes/ta-02.json |
| TA-03 | Entra e clica em Add to cart no Sauce Labs Backpack | O ícone do carrinho mostra o número 1 | gravacoes/ta-03.json |
| TA-04 | Entra, adiciona a mochila, preenche os dados do checkout e conclui | Aparece a mensagem Thank you for your order! | gravacoes/ta-04.json |

## Resultados
| Teste | standard_user | problem_user | Observação |
| --- | --- | --- | --- |
| TA-01 | Passou | [Passou] | [A página Products abre; as fotos estão erradas, mas a verificação só confere o título.] |
| TA-02 | Passou | Não se aplica | Usa senha errada de propósito. |
| TA-03 | Passou | [Passou] | [A mochila entra no carrinho e o contador mostra 1.] |
| TA-04 | Passou | [Falhou] | [Parou no passo (...): o campo Last Name não fica preenchido e aparece "Error: Last Name is required".] |

## Evidências
![TA-01](evidencias/ta-01-passou.png)
![TA-02](evidencias/ta-02-passou.png)
![TA-03](evidencias/ta-03-passou.png)
![TA-04](evidencias/ta-04-passou.png)
![TA-01 problem_user](evidencias/ta-01-problem-user.png)
![TA-03 problem_user](evidencias/ta-03-problem-user.png)
![TA-04 problem_user](evidencias/ta-04-problem-user.png)

Vídeo da reprodução: [evidencias/reproducao-standard-user.mp4](evidencias/reproducao-standard-user.mp4)

## Defeito encontrado
[#1 – [BUG] Checkout: compra não é concluída com problem_user (campo Last Name não aceita texto)](https://github.com/jhannyfer/teste-automatizado-dupla/issues/1)

Encontrado pelo teste automatizado **TA-04** na regressão com o problem_user. Para reproduzir, importe `gravacoes/ta-04-problem-user.json` no Recorder do Chrome e clique em Replay.

## Como reproduzir estes testes
1. Abra o Google Chrome em https://www.saucedemo.com/
2. Abra as Ferramentas do desenvolvedor e o painel Recorder
3. Clique em Import e escolha um arquivo da pasta gravacoes
4. Clique em Replay

## Respostas às perguntas para refletir
1. **O que mudou entre a atividade anterior e esta na classificação do teste? O que continuou igual?**
   Mudou só o modo: antes o teste era manual, e agora é automatizado, porque o Gravador executa os passos e confere o resultado. O motivo também passou a incluir regressão, já que repetimos os testes com o problem_user. Continuaram iguais o nível (sistema), o objetivo (funcional), a visão do código (caixa-preta) e a execução (dinâmico).

2. **Por que um teste automatizado precisa de uma verificação? O que aconteceria sem ela?**
   A verificação é o resultado esperado traduzido para a máquina. Sem ela, o Gravador só repete os cliques e não sabe dizer se o resultado está certo. O teste "passaria" mesmo que a tela mostrasse um erro, então não encontraria defeito nenhum.

3. **Qual teste falhou com o problem_user, e em qual passo? Algum defeito que vocês conhecem do problem_user não foi percebido pela automação? Por quê?**
   [O TA-04 falhou no passo ...: o campo Last Name não aceitou o texto, apareceu "Error: Last Name is required" e a compra não foi concluída.] A automação não percebeu que todas as fotos dos produtos são iguais (o defeito do CT-04 da atividade anterior). O TA-01 passou porque a verificação só confere o título Products, e não as imagens. A automação só encontra o que foi programada para conferir.

4. **Em que situações vale a pena automatizar um teste, e em quais o teste manual é melhor? Deem um exemplo de cada.**
   Vale automatizar o que se repete muitas vezes e tem resultado claro, como o login e a finalização da compra, que precisam ser conferidos a cada versão nova (regressão). O teste manual é melhor para explorar o sistema e avaliar o que é visual ou subjetivo, como perceber que as imagens dos produtos estão trocadas ou se a tela é fácil de usar.

5. **Se a loja ganhasse uma versão nova toda semana, como os arquivos .json que vocês criaram ajudariam a equipe?**
   A cada versão, qualquer pessoa da equipe importaria os arquivos no Recorder e clicaria em Replay, repetindo os mesmos testes em poucos minutos e sempre do mesmo jeito. Se algo que funcionava quebrasse, o teste falharia e mostraria o passo exato. Isso economiza o tempo de refazer tudo à mão e evita esquecer algum passo.
