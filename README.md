# Lab de Deteccao com Amazon GuardDuty e CloudTrail

> Writeup de portfolio. As secoes de analise abaixo estao em branco de proposito:
> serao preenchidas por mim, com as minhas palavras, depois de praticar a triagem.
> Certificado mostra teoria; este lab mostra que eu sei fazer.

Autor: Pedro Carvalho - [LinkedIn](https://www.linkedin.com/in/pedroalvesc/)
Objetivo de carreira: Analista de SOC evoluindo para Cloud Security Engineer

---

## 1. Objetivo

_(2 a 3 frases: o que eu quis provar ou aprender com este lab.)_

## 2. Ambiente

| Item | Valor |
|---|---|
| Nuvem | AWS |
| Regiao | us-east-2 |
| Servicos | Amazon GuardDuty, AWS CloudTrail |
| Tipo de findings | Sample findings do GuardDuty (Sample = true) |

_(Nota de integridade: os findings analisados sao de amostra, gerados por mim no
GuardDuty. A investigacao real no CloudTrail, passo 5, foi feita com uma acao minha
de verdade na conta.)_

## 3. Setup

- [ ] Budget zero-spend criado (higiene de custo)
- [ ] GuardDuty habilitado
- [ ] CloudTrail Event history confirmado
- [ ] Sample findings gerados

_(Prints em `screenshots/contexto/`.)_

---

## 4. Triagem dos findings

Formato do nome de um finding: `ThreatPurpose:Recurso/FamiliaDaAmeaca`.

### Finding 1 - Exfiltration:S3/AnomalousBehavior (Alta)

- O que significa:
- Campos-chave observados:
- MITRE ATT&CK:
- Evidencia a investigar:
- Veredito (VP / FP) e porque:
- Resposta e mitigacao:

_(Prints: `screenshots/f1-exfiltration-s3/`)_

### Finding 2 - Policy:S3/BucketAnonymousAccessGranted (Alta)

- O que significa:
- Campos-chave observados:
- MITRE ATT&CK:
- Evidencia a investigar:
- Veredito (VP / FP) e porque:
- Resposta e mitigacao:

_(Prints: `screenshots/f2-bucket-public/`)_

### Finding 3 - PrivilegeEscalation:Runtime/ContainerMountsHostDirectory (Media)

- O que significa:
- Campos-chave observados:
- MITRE ATT&CK:
- Evidencia a investigar:
- Veredito (VP / FP) e porque:
- Resposta e mitigacao:

_(Prints: `screenshots/f3-container-mount/`)_

### Finding 4 - Trojan:Runtime/DropPoint (Media)

- O que significa:
- Campos-chave observados:
- MITRE ATT&CK:
- Evidencia a investigar:
- Veredito (VP / FP) e porque:
- Resposta e mitigacao:

_(Prints: `screenshots/f4-droppoint/`)_

---

## 5. Investigacao real no CloudTrail

_(Passo 5 do roteiro: criei e deletei um usuario IAM de teste e cacei o rastro no
CloudTrail. Preencher com os campos eventName, userIdentity, sourceIPAddress, eventTime.)_

- O que eu fiz:
- Como apareceu no log:
- Como um analista reconstruiria isso:

_(Prints: `screenshots/cloudtrail/`)_

---

## 6. Licoes aprendidas

_(2 a 4 bullets, incluindo o que deu errado ou surpreendeu no caminho.)_

## 7. Referencias

- Amazon GuardDuty finding types: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html
- MITRE ATT&CK, matriz Cloud: https://attack.mitre.org/matrices/enterprise/cloud/
- AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/
