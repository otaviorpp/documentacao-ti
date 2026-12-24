# Queda de rede

**Objetivo:** achar em que ponto a rede parou, sem mexer em tudo ao mesmo tempo.

**Quando usar:** a internet caiu, um sistema não abre ou um setor inteiro ficou sem rede.

## Antes de mexer

- [ ] **Quem parou?** Uma pessoa, um setor ou a empresa toda.
- [ ] **O que parou?** Tudo, só a internet ou só um sistema.
- [ ] **Quando começou, e o que mudou antes?** Obra, queda de luz, troca de equipamento, atualização.
- [ ] Anotar a hora e avisar que está sendo visto. Isso reduz os chamados repetidos.

| Quem parou | Comece por |
|---|---|
| Uma pessoa | Cabo, Wi-Fi e endereço do computador (passos 1 e 2) |
| Um setor | O switch ou o ponto de acesso que atende o setor (passo 1) |
| Todos, só a internet | Roteador, firewall e operadora (passos 3 e 4) |
| Todos, só um sistema | O servidor ou o site (passos 5 e 6) |

> **Mude uma coisa por vez e anote.** Reiniciar tudo junto pode até resolver, mas apaga a pista da causa.

## Passo a passo

Faça na ordem, em um computador com o problema. O primeiro passo que falhar mostra onde procurar.

1. **Ligação física.** Luz da porta de rede acesa, cabo firme, switch ligado. Teste outro cabo e outra porta. No Wi-Fi, teste com cabo.
2. **Endereço do computador.**

   ```
   ipconfig /all        (Windows)
   ip addr; ip route    (Linux)
   ```

   Endereço começando com `169.254` quer dizer que o computador não recebeu um do DHCP. Se acontece com vários, o problema é o DHCP ou o caminho até ele. Compare rede e gateway com um computador que funciona.
3. **Gateway.** `ping` no endereço do gateway visto no passo 2. Sem resposta, teste em outro computador: há equipamentos que não respondem a ping mesmo funcionando. Se ninguém alcança, veja o roteador ou o firewall.
4. **Internet, sem usar nomes.** `ping 1.1.1.1`. Se o gateway responde e isto não, confira a luz e o painel do equipamento da operadora e rode:

   ```
   tracert -d 1.1.1.1       (Windows)
   traceroute -n 1.1.1.1    (Linux)
   ```

   Se para logo depois do seu roteador, abra chamado na operadora com a hora e este resultado.
5. **Nomes (DNS).** Compare o DNS da empresa com um de fora:

   ```
   nslookup github.com
   nslookup github.com 1.1.1.1
   ```

   Se só o segundo responde, o problema é o DNS da empresa. Se só o primeiro responde, o firewall pode estar bloqueando DNS externo, o que é normal. Para sistemas internos, consulte o nome deles no DNS da empresa.
6. **O sistema.** Teste a porta, porque ping respondendo não prova que o serviço está no ar:

   ```
   Test-NetConnection sistema.empresa.com.br -Port 443    (PowerShell)
   nc -vz sistema.empresa.com.br 443                      (Linux)
   ```

   Se a porta abre e o navegador reclama, confira certificado e domínio com o [verificar-validade](https://github.com/otaviorpp/automacoes-ti/tree/main/verificar-validade).

## Se vai e volta

- **Cai em horários certos:** compare com backup, câmeras e atualizações que usam muita banda.
- **Rede toda lenta e as luzes do switch piscando juntas sem parar:** pode ser um cabo ligando o switch nele mesmo (loop). Procure o último cabo mexido.
- **Um computador perde a rede quando outro liga:** pode ser endereço repetido.
- Deixe um `ping` rodando para o gateway e outro para `1.1.1.1`. Se só o segundo falha, a rede interna está boa.

## Como saber se voltou

- [ ] O computador que tinha o problema acessa o sistema que faltava.
- [ ] Outro computador, de outro setor, também acessa.
- [ ] Telefone, impressoras, câmeras e VPN funcionam, se dependem da mesma rede.
- [ ] Os backups e as rotinas que rodariam durante a queda foram conferidos.
- [ ] Mudanças feitas só para testar foram desfeitas.
- [ ] Quem foi avisado da queda foi avisado da volta.

## Registro

| Início | Volta | Quem parou | Passo que falhou | Causa | O que resolveu | Como evitar |
|---|---|---|---|---|---|---|
| | | | | | | |

## Tenha pronto antes da próxima queda

Guarde uma cópia **fora da rede**, impressa ou no celular:

- Telefone da operadora, número do contrato e do circuito.
- Endereços do roteador, do firewall, dos switches e dos servidores principais.
- Desenho simples da rede: o que liga em quê.
- Quem tem as senhas dos equipamentos e como falar com essa pessoa. As senhas ficam no cofre de senhas, não aqui.
