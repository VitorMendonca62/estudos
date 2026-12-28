---
title: "03 - Matriz Completa do Edital"
---

Legenda: **A** = alta, **M** = média, **B** = baixa. "B" significa estudar por último, não ignorar.

**Ocorrências:** itens na PF 2025 / total no corpus. "—" indica nenhum item no corpus. Tópicos vizinhos podem dividir a mesma contagem; não some a coluna.

**Domínio:** preencha com o seu percentual nas últimas 20 questões do tópico. Abaixo de 70%, volte à teoria; de 70% a 85%, faça mais questões; acima de 85%, só revisão.

## P2 — Conhecimentos específicos de TI

### 6. Segurança da Informação, Gestão de Riscos e Privacidade

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 6.1 | ISO/IEC 27001:2022 e 27002:2022; gestão de riscos | A | 0 / 7 | 27001 traz requisitos do SGSI; 27002 traz 93 controles em 4 temas (organizacionais, pessoas, físicos, tecnológicos) |  |
| 6.1b | Gestão de riscos (título da matéria) | A | 0 / 6 | Identificar, analisar, avaliar e tratar; nível de risco = consequência × probabilidade, não consequência × impacto |  |
| 6.2 | CIS Controls e NIST CSF | A | 0 / 3 | CSF 2.0 tem 6 funções, com Governar; provas antigas cobram as 5 da versão 1.1 |  |
| 6.3 | SSO, SAML, OAuth 2.0 e OIDC | A | 2 / 6 | OAuth autoriza; OIDC acrescenta autenticação sobre o OAuth; SAML usa asserções XML |  |
| 6.3b | MFA e FIDO2/WebAuthn | A | 2 / 6 | Fatores; SMS não blinda contra engenharia social; por que FIDO2 resiste a phishing |  |
| 6.3c | Biometria comportamental, face, íris, voz e digital | M | 2 / 6 | Falsa aceitação × falsa rejeição; biometria é dado sensível na LGPD |  |
| 6.4 | SDL, CLASP e OWASP Top 10 | A | 2 / 3 | Reconhecer a falha em trecho de código; SAST × DAST; confira a edição vigente do Top 10 |  |
| 6.5 | Docker, Kubernetes e runtime security | M | 0 / 2 | Isolamento por namespaces e cgroups; imagem × contêiner; proteção em execução |  |
| 6.6 | OSINT e esteganografia | M | 2 / 2 | Esteganografia oculta a existência; criptografia oculta o conteúdo; técnica LSB |  |
| 6.7 | Evidências digitais e cadeia de custódia | A | 15 / 15 | Ordem de volatilidade, isolamento, cópia forense, hash e registro de cada etapa |  |
| — | Resposta a incidentes (correlato a 6.1 e 15.3) | M | 0 / 2 | Preparação; detecção e análise; contenção, erradicação e recuperação; pós-incidente |  |

### 7. Segurança de Redes e Defesa Cibernética

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 7.1 | Firewall, IPS/IDS, antivírus, EDR, XDR, SOAR, SIEM, NAT, proxy e VPN | A | 2 / 13 | IDS detecta, IPS bloqueia; SIEM correlaciona, SOAR automatiza; EDR no endpoint, XDR em várias camadas |  |
| 7.2 | IPsec, DNSSEC, DMARC, DKIM e SPF | A | 2 / 3 | AH × ESP; KSK assina a ZSK, ZSK assina a zona; DNSSEC não cifra; SPF, DKIM e DMARC se completam |  |
| 7.3 | EAP, WEP, WPA, WPA2, WPA3 e 802.1X | A | 2 / 5 | SAE no WPA3; OWE serve a redes abertas, sem senha; suplicante, autenticador e servidor |  |
| 7.4 | Sniffers e traffic shaping | M | 0 / 2 | Token bucket permite rajadas; leaky bucket suaviza a saída |  |
| 7.5 | DoS, DDoS, phishing, zero-day, spoofing, SQLi, XSS etc. | A | 0 / 6 | Para cada ataque: camada, mecanismo, sinal e defesa |  |
| 7.6 | MITRE ATT&CK e APTs | M | 0 / 1 | Tática é o objetivo; técnica é o modo; procedimento é a execução concreta |  |
| 7.7 | PNCiber | M | 0 / 2 | Decreto 11.856/2023; objetivos e CNCiber |  |
| 7.8 | PNSI | M | 0 / 2 | Decreto 12.572/2025, que revogou o 9.637/2018; ignore material antigo |  |
| 7.9 | E-Ciber | M | 0 / 2 | Decreto 12.573/2025; itens de 2023 usam a estratégia anterior |  |
| 7.10 | Programa de Privacidade e Segurança da Informação (SGD/MGI) | M | — | Finalidade, público e framework do PPSI; tópico escolhido para este edital |  |

### 8. Criptografia e Tecnologias de Proteção de Dados

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 8.1 | Sistemas simétricos e assimétricos | A | 1 / 11 | Qual chave cifra, decifra, assina e verifica |  |
| 8.2 | RSA, AES, ECC, IDEA, Twofish, Blowfish, 3DES e RC4 | A | 1 / 11 | Tabela: tipo, bloco, chave e situação atual. Só o RC4 da lista é cifra de fluxo |  |
| 8.3 | Modos de operação | M | — | ECB, CBC, CTR e GCM; ECB revela padrões; GCM também autentica |  |
| 8.4 | Diffie-Hellman e Protocolo Signal | M | 1 / 1 | DH puro não autentica, daí o MITM; Double Ratchet e sigilo futuro |  |
| 8.5 | Certificação digital | A | 0 / 6 | X.509, cadeia ICP-Brasil; assinatura não dá confidencialidade |  |
| 8.6 | MD5, SHA-1, SHA-2, SHA-3 e colisões | M | 0 / 1 | Colisões sempre existem em teoria; o que importa é a dificuldade de achá-las |  |
| 8.7 | Força bruta, criptoanálise, canal lateral, texto conhecido/escolhido e MITM | M | — | O que o atacante já possui em cada modelo de ataque |  |
| 8.8 | Blockchain e criptomoedas | B | 0 / 1 | Encadeamento por hash, consenso; tensão entre imutabilidade e eliminação na LGPD |  |

### 9. Análise de Código Malicioso e Engenharia Reversa

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 9.1 | Taxonomia de malware | A | 0 / 4 | Vírus precisa de hospedeiro; worm se propaga sozinho; fileless vive na memória; polimórfico muda a forma |  |
| 9.2 | Análise estática e dinâmica, sandbox, ofuscação e compactadores | A | 2 / 5 | Estática não executa; dinâmica executa; entropia alta sugere cifra ou compactação |  |
| 9.3 | Descompilação, debuggers e Assembly | M | 2 / 3 | Disassembler × descompilador × debugger; papel de IDA, Ghidra e x64dbg |  |

### 10. Bancos de Dados e Engenharia de Dados

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 10.1 | Arquitetura, modelos lógicos e representação física | A | 1 / 8 | Níveis conceitual, lógico e físico; formas normais; independência de dados |  |
| 10.2 | SGBDs relacionais e embarcados; SQLite | M | 1 / 1 | Sem servidor, arquivo único, sem usuários nativos; onde aparece em celulares |  |
| 10.3 | SQL | A | 1 / 8 | JOINs, GROUP BY/HAVING, DDL × DML, DROP × DELETE × TRUNCATE |  |
| 10.4 | Transações e análise de logs | A | 1 / 3 | ACID, isolamento, checkpoint, undo e redo |  |
| 10.5 | NoSQL | A | 3 / 4 | Chave-valor, documento, coluna e grafo; BASE e CAP. Tema da discursiva da PF 2018 |  |
| 10.6 | Bancos multidimensionais | M | 1 / 2 | Fato × dimensão, estrela × floco, operações OLAP; aproveite o módulo 7 da Transpetro |  |

### 11. Inteligência Artificial e Aprendizado de Máquina

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 11.1 | Aprendizado supervisionado, não supervisionado, semi e por reforço; análise preditiva | A | 0 / 5 | Classificação × regressão × agrupamento; overfitting × underfitting |  |
| 11.2 | Redes neurais e deep learning | M | 0 / 4 | Camadas, ativação, retropropagação; explicabilidade |  |
| 11.3 | PLN e LLMs | A | 2 / 10 | Transformer, tokens, embeddings, alucinação |  |
| 11.4 | IA generativa | A | 2 / 10 | Generativo modela a distribuição conjunta × discriminativo modela a condicional; GAN; prompt; dados pessoais no treinamento |  |

### 12. Desenvolvimento Web, APIs e Linguagens

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 12.1 | HTML, XML, JSON, REST e GraphQL | A | 2 / 3 | REST é stateless; GraphQL combina recursos numa requisição |  |
| 12.2 | C, Java, JavaScript e Python | A | 2 / 4 | Ler trechos curtos; bytecode e JVM; tipagem |  |
| 12.3 | Orientação a objetos e linguagens procedurais | A | 3 / 3 | Sobrecarga × sobrescrita; Java não tem herança múltipla de classes |  |
| 12.4 | Controle de fluxo | M | 0 / 3 | Teste no início × no fim; quantas vezes o laço executa |  |
| 12.5 | Montadores, compiladores, ligadores e interpretadores | M | — | Entrada e saída de cada tradutor |  |
| 12.6 | SonarQube | M | 1 / 1 | Quality gate × quality profile; bug, vulnerabilidade e code smell |  |

### 13. Sistemas Operacionais, Auditoria e Forense

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 13.1 | Kernel, memória, arquivos, E/S e middleware | M | 1 / 2 | Paginação × segmentação; página × moldura; tipos de kernel |  |
| 13.2 | NTFS, FAT32, exFAT, EXT3, EXT4 e XFS | A | 2 / 6 | Tabela: tamanho máximo, journaling, metadados (MFT × inode) e permissões |  |
| 13.3 | Recuperação de dados em disco e nuvem | M | 0 / 1 | Recuperação por metadados × file carving; efeito do TRIM; snapshots e logs |  |
| 13.4a | Windows | A | 2 / 6 | Registro, eventos, permissões NTFS, AD e GPO |  |
| 13.4b | Linux | A | 3 / 3 | chmod octal e simbólico; systemd × journald; /var/log |  |
| 13.4c | Android e iOS | A | 2 / 2 | UID por app, sandbox, permissões, ASLR e criptografia |  |

### 14. Redes de Computadores e Computação em Nuvem

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 14.1–14.3 | Tipos, topologias, comutação e interconexão | M | — | Circuitos × pacotes × células; hub, bridge, switch e roteador por camada |  |
| 14.4 | OSI, TCP/IP, cliente-servidor e P2P | A | 0 / 7 | Protocolo → camada → função |  |
| 14.5 | Ethernet, 802.11, Bluetooth e redes móveis | M | 0 / 8 | Faixas e taxas do 802.11; CSMA/CD × CSMA/CA |  |
| 14.6 | IP, TCP, UDP, SCTP, ARP, TLS, OSPF, BGP, DNS, DHCP, ICMP, SSH, HTTP, e-mail | A | 2 / 11 | Porta, camada, transporte e par confundível; OSPF interno × BGP externo |  |
| 14.7 | Tor | B | — | Roteamento em cebola: entrada, intermediário e saída |  |
| 14.8–14.10 | Nuvem: serviço, implantação e tipos de serviço | A | 0 / 25 | Quem gerencia o quê em IaaS, PaaS e SaaS; características essenciais do NIST |  |

### 15. Governança de TI e Legislação Aplicada

| Item | Tópico | Prioridade | Ocorrências | Foco | Domínio |
|---|---|:---:|:---:|---|:---:|
| 15.1 | ITIL 4 | M | 0 / 6 | Quatro dimensões; incidente × problema × requisição; cadeia de valor |  |
| 15.2 | Marco Civil: provedores e logs | A | 1 / 2 | Conexão: 1 ano; aplicações: 6 meses; art. 19 após os Temas 987 e 533 do STF |  |
| 15.3 | Resolução CD/ANPD nº 15/2024 | A | — | Quando comunicar, prazo de 3 dias úteis, conteúdo e registro do incidente |  |

## P1 — Conhecimentos básicos

Aqui a prioridade vem da extensão no edital, da ligação com o órgão e do perfil da ANTT, da ANM e da ANAC. Não há contagem de incidência.

### 1. Língua Portuguesa

| Item | Tópico | Prioridade | Foco | Domínio |
|---|---|:---:|---|:---:|
| 1.1–1.2 | Interpretação, tipos e gêneros | A | "Infere-se" × "de acordo com o texto" |  |
| 1.4 | Coesão, conectores, tempos e modos | A | Referente do pronome; troca de conectivo |  |
| 1.5 | Morfossintaxe, pontuação, concordância, regência e crase | A | Vírgula que muda correção × vírgula que muda sentido |  |
| 1.6 | Reescrita | A | Julgar correção **e** sentido, separadamente |  |
| 1.7 | Redação oficial | M | Fechos, padrão ofício, exposição de motivos |  |
| 1.3 | Ortografia | B | Estudar pelos erros da própria redação |  |

### 2. Ética Pública

| Item | Tópico | Prioridade | Foco | Domínio |
|---|---|:---:|---|:---:|
| 2.1 | Decreto 1.171/1994 | A | Comissão de ética só aplica censura |  |
| 2.2 | Lei 8.112/1990: deveres | A | Deveres, proibições e limites da obediência |  |
| 2.3 | Lei 12.813/2013, arts. 3º a 5º, 8º e 10 | M | Informação privilegiada e a quem consultar |  |
| 2.3b | Lei 9.784/1999, arts. 18 a 21 | M | Impedimento (objetivo) × suspeição (amizade ou inimizade) |  |

### 3. Regulação e Agências Reguladoras

| Item | Tópico | Prioridade | Foco | Domínio |
|---|---|:---:|---|:---:|
| 3.1 | Falhas de mercado e de governo | A | Seleção adversa (antes) × perigo moral (depois) |  |
| 3.2 | Lei 13.848/2019 | A | AIR, consulta e audiência públicas, agenda, controle |  |
| 3.3–3.8 | Governança, agenda e avaliação de resultado | M | AIR (antes) × ARR (depois) |  |
| 3.9 | Regulação responsiva | A | Pirâmide: da persuasão à sanção; aplicável à ANPD |  |
| 3.10–3.11 | Agências: histórico, natureza e autonomia | A | Autarquia especial; vínculo sem hierarquia |  |
| 3.12 | Transformação digital e IA na regulação | M | Bom candidato a tema de redação |  |
| 3.13 | LINDB, arts. 20 a 30 | A | Consequências práticas, transição, erro grosseiro |  |
| 3.14 | Lei 13.874/2019 | M | Direitos, abuso regulatório e AIR |  |

### 4. Direito Administrativo

| Item | Tópico | Prioridade | Foco | Domínio |
|---|---|:---:|---|:---:|
| 4.2 | Atos: requisitos, atributos e extinção | A | Anulação retroage; revogação não |  |
| 4.4 | Poderes | A | Polícia, regulamentar, abuso |  |
| 4.6 | Organização administrativa | A | Descentralização × desconcentração |  |
| 4.7 | Controle e improbidade | A | Improbidade exige dolo |  |
| 4.8–4.9 | Lei 9.784/1999, delegação e avocação | A | O que não se delega; prazos; decadência |  |
| 4.10 | LAI e decretos | A | Prazos, recursos e graus de sigilo; encontro com a LGPD |  |
| 4.3 | Agentes públicos | M | Lei 8.112 e regras constitucionais |  |
| 4.11 | Lei 9.986/2000 | M | Mandato, perda e quarentena |  |
| 4.1, 4.5 | Conceito, fontes e princípios | M | Expressos × implícitos |  |

### 5. Proteção de Dados, Crianças e Plataformas

| Item | Tópico | Prioridade | Foco | Domínio |
|---|---|:---:|---|:---:|
| 5.2 | LGPD: conceitos, princípios e bases legais | A | Dado comum × sensível; anonimizado × pseudonimizado |  |
| 5.2b | Direitos, agentes e encarregado | A | Controlador decide; operador executa; encarregado comunica |  |
| 5.2c | Resolução CD/ANPD nº 18/2024 | A | Indicação, atribuições e conflito de interesse do encarregado |  |
| 5.2d | Incidentes, sanções, transferência internacional e setor público | A | Multa de até 2% do faturamento, com teto de R$ 50 milhões por infração |  |
| 5.3 | ECA Digital: Lei 15.211/2025 e Decreto 12.880/2026 | A | Aferição de idade, supervisão parental, caixas de recompensa, sanções |  |
| 5.4 | Marco Civil e Decretos 12.975 e 12.976/2026 | A | Responsabilidade após o STF; novas competências da ANPD |  |
| 5.5 | ANPD: competências e Regimento (Resolução nº 36/2026) | A | Quem decide o quê; use só material de 2026 |  |
| 5.1 | Direitos fundamentais e ambiente digital | M | Proteção de dados no art. 5º da Constituição |  |

> [!warning] Leis: confira a data do material
> LGPD, Marco Civil, PNSI, E-Ciber e a própria ANPD mudaram em 2025 e 2026. Estude pelo texto atual no Planalto e no site da ANPD. Questões antigas sobre o art. 19 do Marco Civil podem ter gabarito superado.
