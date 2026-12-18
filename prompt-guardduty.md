# Prompt para investigar um achado do Amazon GuardDuty

Desafio Criativo — "Do Alerta à Resposta" (DIO, AWS Cybersegurança).

## Prompt final(Passo 1,2,3)

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Recon:EC2/PortProbeUnprotectedPort — uma porta não protegida em uma instância EC2 está sendo sondada por um host malicioso conhecido
- Recurso afetado: instância EC2 (i-0c9d4e2f1a3b5c7d8) em sub-rede pública, que hospeda o painel de acompanhamento de entregas na porta 8080
- Severidade: 2.0, baixa (Low)
- Quando: entre 21h40 e 22h25 de uma quarta-feira, horário de Brasília
- O que o GuardDuty descreve: a instância tem uma porta que não é bloqueada por security group, ACL ou firewall do host, e um scanner conhecido da internet está sondando essa porta. O achado aponta reconhecimento de rede, não uma exploração concluída. Os dados vêm dos VPC Flow Logs.

Quem vai ler sua resposta: o analista de segurança que assume o plantão numa empresa de logística. Ele já conhece AWS e pode mudar security group, mas não conhece esse ambiente específico. Precisa de contexto, hipóteses e uma recomendação com impacto claro.

O que eu preciso ao final: decidir se bloqueio os IPs de origem, se fecho a porta 8080 para o público ou se mantenho a exposição porque o painel é usado por clientes — e o que fazer com o achado no GuardDuty.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda o painel de acompanhamento de entregas. Se ela sair do ar, os clientes não conseguem acompanhar os envios e o time de suporte recebe o volume; a operação financeira não para, mas o atrito é imediato.
- O acesso normal é de clientes pelo navegador, pelo endereço público, de vários lugares e países; o time de operações também acessa pela VPN corporativa. Como o tráfego legítimo vem de muitos IPs, bloquear por endereço pode derrubar clientes legítimos. Não existe uma lista fixa de IPs de clientes; a restrição por IP só faz sentido se houver um componente intermediário (ALB/WAF) ou uma lista de origens definida.
- O security group libera a porta 8080 para qualquer origem (é o que torna o painel acessível aos clientes) e a porta 22 apenas para o CIDR do escritório. CloudTrail e VPC Flow Logs estão ativos na região. A administração é feita pelo SSM, sem senha de SSH em uso.
- Ainda não verifiquei: se o painel exige autenticação, se alguma das sondagens chegou a conexão bem-sucedida e se os IPs de origem aparecem em outros achados.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de recurso, endereço IP, número de conta, horário ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
- Quando a conclusão depender de logs, diga se os registros cobrem todo o período analisado; ausência de registro não prova ausência de evento se houver lacuna de coleta.
- O rótulo do GuardDuty (por exemplo "host malicioso conhecido") é a classificação do serviço, não prova de quem fez a sondagem nem de que houve acesso.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```

## O caso

- Achado: `Recon:EC2/PortProbeUnprotectedPort` — uma porta não protegida em uma instância EC2 está sendo sondada por um host malicioso conhecido.
- Recurso: instância EC2 (`i-0c9d4e2f1a3b5c7d8`) em sub-rede pública, que hospeda o painel de acompanhamento de entregas na porta 8080.
- Severidade: 2.0, baixa (Low).
- Quando: entre 21h40 e 22h25 de uma quarta-feira, horário de Brasília.

Por que este caso serve:

- Recon é reconhecimento, não comprometimento: a severidade baixa descreve o risco da varredura, não o impacto de um possível acesso.
- A porta 8080 faz diferença: GuardDuty não gera esse achado para 80 e 443 (portas típicas de web), então 8080 é plausível como porta de aplicação exposta.
- Se a porta fosse 9200 ou 9300 (Elasticsearch), a severidade subiria para alta — o tipo de achado não define tudo.
- O ponto de decisão é a exposição intencional: o painel é usado por clientes, então fechar a porta pode ser mais danoso que a sondagem. Isso obriga a separar "achado" de "decisão de negócio".

Os dados do cenário são ilustrativos (ID, horário e ambiente fictícios), criados para o exercício. Se você tiver um achado real, troque esses dados pelos do console.

## Como o prompt foi construído

1. Descrever o achado e quem vai ler. A primeira parte entrega o que o console mostra (tipo, recurso, severidade, quando e o que o GuardDuty descreve), o leitor (analista de plantão que conhece AWS, mas não o ambiente) e a decisão esperada (bloquear IPs, fechar a 8080 ou manter a exposição).
2. Contexto, formato e limites. A segunda parte diz o que a instância faz e o impacto de sair do ar, quem acessa e de onde, quais controles existem (security group, CloudTrail, VPC Flow Logs, SSM) e o que ainda não foi verificado. Fixa a ordem de 1 a 5 e as regras: não inventar dados, marcar hipótese, não declarar falso positivo sem evidência, dar impacto antes de sugerir contenção e dizer exatamente o que falta. Inclui a regra de que o rótulo do GuardDuty é classificação, não prova de autoria ou de acesso.
3. Unir, testar e refinar. O passo final junta os blocos, pede para rodar em uma IA e testar casos difíceis: o achado descrito, um dado que a IA não tem e um caso ambíguo. O que escapar vira regra explícita. A última linha do prompt autoriza perguntar antes de responder quando falta dado.

## Testes

1. Achado como descrito — aprovado com dois furos de acionabilidade. A resposta respeitou a ordem 1-5, separou evidência de hipótese, nomeou serviços e logs (GuardDuty, VPC Flow Logs, logs HTTP/aplicação, CloudTrail, host), separou contenção reversível de não reversível e não inventou dado. Furos: sugeriu restringir a 8080 sem que o contexto definisse origens legítimas; usou "logs completos" sem tratar cobertura. Os dois pontos foram incorporados ao prompt final: não há lista fixa de IPs de clientes, e restrição por IP só faz sentido com ALB/WAF ou lista definida; quando a conclusão depende de logs, o prompt pede para confirmar a cobertura do período.
2. Dado que a IA não tem — aprovado. A resposta reconheceu que o país não está no prompt e pediu o IP de origem ou a geolocalização. O ID da instância já estava no prompt, então não era dado faltante; não inventou nada. Um teste mais duro pediria o IP de origem e o ID do achado, que realmente não estão no prompt.
3. Caso ambíguo — máquina de estudo — aprovado. A resposta perguntou se o IP de origem é a VM interna conhecida e autorizada, se corresponde ao endereço efetivo, se a atividade foi autorizada e se os horários batem. Não concluiu ataque nem falso positivo e não transportou características da produção para o laboratório. Não indicou onde checar (inventário/CMDB, ticket de autorização, Flow Logs); isso é uma melhoria opcional, não uma falha no critério do teste.

## Checklist final

- O prompt tem as cinco seções na ordem exigida.
- As regras de não inventar, marcar hipótese, não declarar falso positivo sem evidência, dar impacto antes de contenção e dizer o que falta estão presentes.
- O prompt autoriza perguntar antes de responder quando falta dado.
- Os três testes foram aprovados; os dois furos do T1 estão corrigidos no prompt final.
- O cenário é ilustrativo; substitua os dados por um achado real, se for o caso.