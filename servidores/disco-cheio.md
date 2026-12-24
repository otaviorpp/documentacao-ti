# Disco cheio

**Objetivo:** liberar espaço sem apagar o que não volta, e descobrir o que encheu.

**Quando usar:** o disco de um servidor passou do limite, ou um sistema parou com erro de falta de espaço.

## Antes de apagar

- [ ] **Qual disco encheu?** O do sistema, o dos dados ou o do backup.
- [ ] **O que já parou?** Banco de dados sem espaço é o mais urgente.
- [ ] **Encheu de repente ou aos poucos?** De repente costuma ser log de erro repetido, cópia duplicada ou rotina que falhou no meio.
- [ ] Conferir quando foi o último backup bom, antes de mexer.

> **Nunca apague arquivo de dentro da pasta de um banco de dados**, mesmo que o nome tenha "log". São os registros de transação, e sem eles o banco pode não abrir mais.

## Passo a passo

1. **Confirme o espaço.**

   ```
   Get-PSDrive -PSProvider FileSystem    (PowerShell)
   df -h                                 (Linux)
   df -i                                 (Linux, quando há espaço e mesmo assim dá erro)
   ```
2. **Ache o que ocupa.** Comece pela raiz do disco cheio e desça na pasta maior.

   Windows, os 20 maiores arquivos:

   ```
   Get-ChildItem D:\ -Recurse -File -ErrorAction SilentlyContinue |
     Sort-Object Length -Descending | Select-Object -First 20 Length, LastWriteTime, FullName
   ```

   Linux, as maiores pastas do mesmo disco:

   ```
   du -xh --max-depth=1 /var | sort -h
   ```
3. **Escolha o que sai, nesta ordem:**

   | O que é | O que fazer |
   |---|---|
   | Lixeira, temporários e instaladores antigos | Pode apagar |
   | Log antigo de aplicação | Compactar ou mover. Se o programa ainda usa o arquivo, faça pela rotação de log dele |
   | Cópias de backup velhas | Só apagar depois de provar que a mais nova restaura |
   | Snapshots e checkpoints de máquina virtual | Remover pelo painel do Hyper-V ou do Proxmox, nunca apagando o arquivo |
   | Arquivos de usuários | Falar com o dono antes |
   | Dados de banco | Não mexer por fora. Usar as ferramentas do próprio banco |

4. **Se não dá para apagar nada,** aumente o disco virtual ou mova uma pasta para outro disco, com o serviço parado.
5. **Suba o que parou** e confira se voltou a gravar.
6. **Corrija a causa.** Liberar espaço sem isso só adia a próxima vez.

No Linux, se você apagou e o espaço não voltou, algum programa ainda segura o arquivo aberto. `lsof +L1` mostra qual. Reiniciar esse serviço libera.

## Como saber se deu certo

- [ ] O disco tem folga de novo, com margem para pelo menos algumas semanas.
- [ ] O sistema que parou grava dados novos.
- [ ] O backup seguinte terminou e foi conferido.
- [ ] A causa está escrita no registro.

## Registro

| Data | Servidor e disco | Livre antes | Livre depois | O que encheu | O que foi removido | Como evitar |
|---|---|---|---|---|---|---|
| | | | | | | |

## Para não repetir

- Conferir todo dia com o [espaco-em-disco](https://github.com/otaviorpp/automacoes-ti/tree/main/espaco-em-disco), que estima em quantos dias enche.
- Definir quantas cópias de backup ficam guardadas.
- Ligar a rotação de log dos sistemas que escrevem muito.
- Manter dados e sistema em discos separados, para um não derrubar o outro.
