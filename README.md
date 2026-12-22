# Lab de detecção com Amazon GuardDuty e CloudTrail

Sou Pedro Carvalho, estudante de Segurança da Informação com foco em SOC e Blue Team. Neste lab eu pratiquei triagem de alertas em nuvem com Amazon GuardDuty e investigação de eventos com AWS CloudTrail.

## Objetivo

Eu quis entender como um analista SOC lê um finding do GuardDuty, separa o que é sinal do que é ruído e usa o CloudTrail na investigação. Também quis praticar a escrita da triagem aplicando a regra dos 5W em cada finding: who, quem fez a ação e qual identidade foi afetada; what, o que aconteceu; when, quando aconteceu; where, onde aconteceu, em qual recurso e região; e why, por que aquilo é suspeito e qual impacto pode gerar.

## Ambiente

- Nuvem: AWS
- Região: us-east-2
- Serviços: Amazon GuardDuty e AWS CloudTrail
- Findings analisados: sample findings do GuardDuty, gerados pela própria AWS para estudo

## Como eu montei

1. Criei um alerta de orçamento zero spend para manter higiene de custo durante o lab.
2. Habilitei o Amazon GuardDuty na conta.
3. Confirmei o histórico de eventos do AWS CloudTrail.
4. Gerei os sample findings no console do GuardDuty.
Os prints de cada etapa estão na pasta screenshots do repositório.

5. Fiz a triagem de quatro findings e depois investiguei um evento real no CloudTrail.

## Triagem dos findings

O nome de um finding do GuardDuty segue o formato propósito da ameaça, recurso afetado e família da ameaça. Eu analisei quatro findings de severidade alta e média.

### Finding 1 - Exfiltration:S3/AnomalousBehavior (Alta)

- Resumo do alerta: comportamento anômalo de leitura em bucket S3 compatível com exfiltração de dados, com volume e padrão fora do uso normal daquele recurso.
- Evidências observadas: recurso afetado, identidade que acessou, endereço IP do ator, APIs de ação chamadas e anomalia de volume, todos registrados nos prints deste finding.
- MITRE ATT&CK: exfiltração de dados de armazenamento em nuvem.
- Investigação: chamadas de leitura do S3 no CloudTrail no período, identidade e IP de origem, bucket acessado e se o volume foge da linha de base.
- Classificação: verdadeiro positivo de laboratório, porque o finding é um sample gerado pela AWS para estudo e os campos mostram o padrão que eu investigaria em um alerta real.
- Contenção e mitigação: isolar a identidade suspeita, revisar a política do bucket, bloquear a origem se necessário e buscar as leituras do período no CloudTrail.

Prints deste finding na pasta screenshots/f1-exfiltration-s3.

### Finding 2 - Policy:S3/BucketAnonymousAccessGranted (Alta)

- Resumo do alerta: um bucket S3 recebeu acesso anônimo e ficou público, expondo os objetos para qualquer pessoa na internet.
- Evidências observadas: bucket afetado, política aplicada, identidade que alterou a política e horário da alteração.
- MITRE ATT&CK: exposição de dados por configuração insegura de armazenamento em nuvem.
- Investigação: quem alterou a política do bucket no CloudTrail, quais objetos ficaram expostos e se houve acesso externo depois da alteração.
- Classificação: verdadeiro positivo de laboratório, porque bucket público é exposição real de dados mesmo quando a alteração foi intencional no estudo.
- Contenção e mitigação: remover o acesso público, ativar o bloqueio de acesso público, revisar os logs de acesso ao bucket e corrigir a política para o menor privilégio.

Prints deste finding na pasta screenshots/f2-bucket-public.

### Finding 3 - PrivilegeEscalation:Runtime/ContainerMountsHostDirectory (Media)

- Resumo do alerta: um contêiner montou um diretório do host, o que pode permitir escalação de privilégio e fuga do contêiner para a máquina hospedeira.
- Evidências observadas: tarefa e imagem do contêiner, diretório do host montado, usuário que iniciou a tarefa e horário do evento.
- MITRE ATT&CK: escalação de privilégio em ambiente de contêiner.
- Investigação: definição da tarefa, quem iniciou o contêiner, qual diretório foi montado e se houve leitura ou escrita fora do contêiner.
- Classificação: verdadeiro positivo de laboratório, porque montar diretório do host quebra o isolamento esperado do contêiner.
- Contenção e mitigação: encerrar a tarefa suspeita, revisar a definição da tarefa, restringir permissões de montagem e revisar a imagem utilizada.

Prints deste finding na pasta screenshots/f3-container-mount.

### Finding 4 - Trojan:Runtime/DropPoint (Media)

- Resumo do alerta: um processo em contêiner acessou um endereço conhecido por hospedar malware, o que indica possível download de artefato malicioso.
- Evidências observadas: processo que fez a conexão, domínio ou endereço IP de destino, horário e tarefa envolvida.
- MITRE ATT&CK: comunicação com infraestrutura controlada pelo atacante para entrega de malware.
- Investigação: processo e imagem do contêiner, destino acessado, se houve download de arquivo e quais outros destinos a tarefa contatou.
- Classificação: verdadeiro positivo de laboratório, porque o destino é conhecido por hospedar malware e o acesso partiu de dentro do contêiner.
- Contenção e mitigação: isolar a tarefa, bloquear o destino, revisar a imagem em busca do artefato malicioso e trocar credenciais que a tarefa utilizava.

Prints deste finding na pasta screenshots/f4-droppoint.

## Investigação real no CloudTrail

Além dos sample findings, eu criei e deletei um usuário IAM de teste e depois cacei o rastro no CloudTrail. Eu procurei pelos campos de nome do evento, identidade do usuário, endereço IP de origem e horário do evento. Com esses campos um analista reconstrói a linha do tempo: quem criou o usuário, de qual IP, em que horário e quando ele foi removido. Esse é o mesmo raciocínio que eu usaria para investigar criação de usuário não autorizada em um incidente real.

Prints desta investigação na pasta screenshots/cloudtrail.

## O que eu aprendi

- O nome do finding já entrega propósito, recurso e família da ameaça, e isso acelera a primeira leitura do alerta.
- Sample finding serve para treinar triagem, mas não substitui evidência real de log.
- CloudTrail é a fonte que transforma alerta em linha do tempo com identidade, ação, IP e horário.
- Higiene de custo faz parte do lab em nuvem: alerta de orçamento antes de habilitar serviço.

## Limitações deste lab

- Os quatro findings analisados são sample findings gerados pela AWS, não incidentes reais da minha conta.
- Eu não implementei resposta automática nem integração com SIEM neste lab.
- A investigação no CloudTrail foi feita com um usuário IAM de teste criado e deletado por mim.
- Este projeto é prática de estudo em laboratório, não experiência profissional.

## Referências

- Documentação de tipos de findings do Amazon GuardDuty
- Matriz MITRE ATT&CK para nuvem
- Documentação do AWS CloudTrail
