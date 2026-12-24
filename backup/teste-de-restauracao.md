# Teste de restauração de backup

**Objetivo:** provar que a cópia volta a funcionar e saber quanto tempo isso leva.

**Quando fazer:** todo mês, e depois de mudar servidor, banco ou programa de backup.

## Antes de começar

- [ ] Escolher um lugar separado da produção: outra máquina virtual ou um banco com outro nome.
- [ ] Conferir se há espaço para os dados descompactados.
- [ ] Ter à mão a senha da cópia, se ela for criptografada. Senha guardada só no servidor que caiu não serve.
- [ ] Combinar quem do setor vai conferir os dados.

> **Nunca restaure por cima da produção.** Confira o nome do servidor e do banco de destino antes de cada comando.

## Passo a passo

1. **Escolha a cópia.** Use a mais nova. De vez em quando, use uma antiga, para provar que o histórico também serve.
2. **Confira o arquivo.** O [conferir-backup](https://github.com/otaviorpp/automacoes-ti/tree/main/conferir-backup) mostra idade, tamanho e se ele abre.
3. **Anote a hora de início.**
4. **Restaure no lugar separado.** Exemplo com PostgreSQL e uma cópia feita com `pg_dump -Fc`:

   ```
   createdb teste_restauracao
   pg_restore --exit-on-error --no-owner -d teste_restauracao banco.dump
   ```

   Para uma máquina virtual, restaure com outro nome e **com a rede desligada**, para não haver duas máquinas com o mesmo endereço.
5. **Anote a hora do fim.** A diferença é o tempo real de volta.
6. **Confira os dados** (próxima seção).
7. **Registre o resultado** e apague o ambiente de teste. Ele tem dados reais.

## Como saber se deu certo

- [ ] A restauração terminou sem erro.
- [ ] As tabelas ou pastas principais existem e a quantidade de registros faz sentido.
- [ ] O registro mais recente é da data esperada. A distância até o momento da cópia mostra quanto se perderia.
- [ ] O sistema abre usando os dados restaurados.
- [ ] Alguém do setor conferiu um caso conhecido, como o último pedido do dia.

Se um item falhar, o teste falhou, mesmo que o arquivo abra.

## Registro

| Data | Sistema | Cópia usada | Tempo de volta | Dados até | Resultado | Quem conferiu |
|---|---|---|---|---|---|---|
| | | | | | | |

## Se falhar

1. Trate como urgente: a empresa está sem cópia comprovada daquele sistema.
2. Faça uma cópia manual da produção e teste essa cópia.
3. Tente a cópia anterior, para descobrir desde quando o problema existe.
4. Corrija a causa e repita o teste inteiro.

## Perguntas que o teste responde

- Quanto tempo o sistema fica parado se o servidor queimar hoje?
- Quanto trabalho se perde entre a última cópia e a falha?
- Outra pessoa consegue restaurar seguindo este guia?
