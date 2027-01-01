# Registro de chamado

**Objetivo:** quem ler o chamado depois entende o que houve e o que foi feito, sem perguntar de novo.

**Quando usar:** ao abrir, escalar ou fechar um chamado. Serve para GLPI, Jira ou qualquer outra ferramenta.

## Ao abrir

- [ ] **O que acontece,** com a mensagem de erro copiada.
- [ ] **Quem é afetado:** uma pessoa, um setor ou a empresa toda.
- [ ] **Desde quando,** e o que mudou antes disso.
- [ ] **O que ficou parado,** e se existe outro jeito de trabalhar enquanto isso.

A prioridade sai do impacto e da urgência, não de quem pediu.

| | Dá para esperar | Trabalho parado |
|---|---|---|
| Uma pessoa | Baixa | Média |
| Um setor | Média | Alta |
| A empresa toda | Alta | Crítica |

> Nunca escreva senha no chamado, nem deixe aparecer em captura de tela.

## Durante

1. Anote cada teste e o resultado, também os que não resolveram.
2. Avise o usuário quando o prazo mudar, antes de ele cobrar.
3. Se voltar a funcionar sozinho, não feche como resolvido: anote o que foi visto e acompanhe.

## Ao escalar para o N2 ou N3

- [ ] Resumo em uma frase.
- [ ] Passos para repetir o erro.
- [ ] O que já foi testado e o resultado.
- [ ] Horário do erro, equipamento e usuário afetado.

## Ao fechar

- [ ] **Causa,** ou "causa não encontrada", com o que foi descartado.
- [ ] **Solução,** com detalhe suficiente para repetir.
- [ ] O usuário confirmou que voltou.
- [ ] Se já aconteceu antes, ligar aos chamados anteriores e abrir a investigação da causa.

## Exemplo (inventado)

| Campo | Fraco | Bom |
|---|---|---|
| Título | Internet ruim | Setor fiscal sem rede desde 9h10 |
| Causa | Problema na rede | Cabo do switch do setor solto depois da limpeza da sala |
| Solução | Resolvido | Cabo encaixado e preso; 6 computadores testados |

## Como saber se deu certo

Outra pessoa consegue repetir a solução só lendo o chamado.
