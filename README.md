# Auditoria de autenticação e segurança de senhas com Kali Linux e Medusa

Projeto do bootcamp Santander Cybersecurity, na DIO. O objetivo foi montar um laboratório isolado, reconhecer serviços de rede, estudar os riscos de autenticação fraca e identificar medidas de prevenção contra ataques de força bruta.

## Ambiente utilizado

O laboratório foi montado no VirtualBox, em um computador com Windows 11 e 16 GB de RAM. Foram utilizadas duas máquinas virtuais, conectadas à rede interna `CyberLab` (modo Internal Network, diferente do modo bridge).

| Máquina | Função | IPv4 |
|---|---|---|
| Kali Linux | Estação de auditoria | 192.168.50.10/24 |
| Metasploitable 2 | Servidor vulnerável de treinamento | 192.168.50.20/24 |

A rede não foi conectada à rede doméstica nem utilizada para testar sistemas externos.

![Máquinas virtuais inicializadas](images/01-ambiente.webp)

## Etapas práticas

### 1. Configuração e conectividade

Inicialmente, as interfaces não possuíam IPv4. Após configurar endereços estáticos, foi possível estabelecer a comunicação entre as VMs.

No Kali:

```bash
ping -c 4 192.168.50.20
```

Resultado: 4 pacotes enviados e recebidos, 0% de perda e tempo médio de resposta de 0,250 ms.

![Verificação dos endereços e ping](images/02-conectividade.webp)

### 2. Ferramentas

Foram conferidas as ferramentas disponíveis utilizando `medusa -V`, `smbclient --version` e `nmap --version`.

| Ferramenta | Versão |
|---|---|
| Medusa | 2.3 |
| SMBClient | 4.24.6 |
| Nmap | 7.99 |

![Versões das ferramentas](images/03-ferramentas.webp)

### 3. Identificação dos serviços SMB

Com o Nmap, foram analisadas apenas as portas do serviço SMB no servidor do laboratório.

```bash
nmap -sV -p 139,445 192.168.50.20
```

| Porta | Estado | Serviço identificado |
|---|---|---|
| 139/TCP | Aberta | Samba smbd |
| 445/TCP | Aberta | Samba smbd |

O aviso de DNS foi observado porque o ambiente isolado não possuía resolução de nomes configurada. Isso não impediu a análise pelo endereço IP.

![Resultado do Nmap](images/04-nmap.webp)

### 4. Estudo do Medusa

O Medusa é uma ferramenta de auditoria de autenticação que oferece módulos para diferentes serviços. Foi consultada a documentação local do módulo SMB:

```bash
medusa -M smbnt -q
```

A ajuda permite compreender como o módulo distingue credenciais válidas de diferentes níveis de acesso. Uma autenticação bem-sucedida não significa necessariamente que a conta possui privilégios administrativos.

![Documentação do módulo SMB](images/05-medusa.webp)

### 5. Análise da configuração do Samba

No próprio Metasploitable, a configuração foi inspecionada com `sudo testparm -s`. O compartilhamento `[tmp]` apresentava os seguintes parâmetros:

| Parâmetro | Valor | Implicação |
|---|---|---|
| path | /tmp | Diretório compartilhado |
| guest ok | Yes | Possibilidade de acesso como convidado |
| read only | No | Possibilidade de escrita, dependendo das permissões |
| locking | No | Bloqueio de arquivos desativado |

![Configuração do Samba](images/06-samba.webp)

Também foram localizados os logs do serviço em `/var/log/samba/`. A existência desses arquivos não comprova, por si só, que todas as tentativas de autenticação estejam sendo registradas.

### 6. Validação de acesso autorizado

O SMBClient foi utilizado para listar compartilhamentos com a conta conhecida do laboratório. A compatibilidade com o servidor legado exigiu permitir NT1 (SMB1) no cliente exclusivamente para o teste.

Foram visualizados os compartilhamentos `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`. O servidor se identificou como Samba 3.0.20-Debian. A listagem não demonstra acesso de escrita nem privilégio administrativo nesses compartilhamentos.

![Listagem de compartilhamentos](images/07-smbclient.webp)

## Conceitos estudados

| Técnica | Descrição | Medidas de prevenção |
|---|---|---|
| Força bruta | Tentativas de descobrir uma senha por repetição de combinações. | Limitação de tentativas, senhas longas e únicas, alertas. |
| Ataque de dicionário | Tentativas baseadas em uma lista de senhas candidatas (wordlist). | Bloqueio de senhas comuns, gerenciadores de senhas, MFA. |
| Password spraying | Uso de poucas senhas candidatas em várias contas. | Monitoramento agregado por IP e por conta, MFA, políticas de senha. |
| Credential stuffing | Reutilização de credenciais que vazaram de outros serviços. | Senhas exclusivas, MFA e verificação de credenciais comprometidas. |

Os cenários propostos no desafio incluem FTP, autenticação web no DVWA e SMB. O FTP tradicional transmite dados sem a proteção de criptografia de transporte; a recomendação é preferir SFTP ou FTPS quando aplicável. No cenário web, mecanismos de limitação de requisições e MFA ajudam a proteger o processo de login. No SMB, é necessário restringir o acesso à rede, privilegiar versões modernas do protocolo e monitorar eventos de autenticação.

Uma wordlist é composta por entradas para teste, normalmente uma por linha. Ela deve ser elaborada com dados fictícios ou expressamente autorizados em um laboratório, sem expor credenciais reais.

## Recomendações de mitigação

- Desativar SMB1 em sistemas de produção e atualizar o servidor Samba.
- Eliminar credenciais padrão, utilizar senhas fortes e únicas e aplicar MFA onde houver suporte.
- Desabilitar compartilhamentos desnecessários e acesso de convidados quando não forem necessários.
- Aplicar o princípio do menor privilégio e restringir permissões de escrita.
- Segmentar a rede e limitar a exposição das portas de administração e compartilhamento.
- Registrar e monitorar falhas de autenticação, avaliando tentativas distribuídas entre contas.
- Adotar limitação progressiva de tentativas, considerando também possíveis impactos de bloqueios indevidos.

## Limitações e conclusão

Esta entrega utiliza a possibilidade de adaptação prevista no desafio. Foram executados a montagem das VMs, o teste de conectividade, a identificação de serviços, a consulta ao módulo Medusa, a inspeção do Samba e a listagem de compartilhamentos com credenciais conhecidas.

Não foram executadas tentativas automatizadas de força bruta em FTP ou DVWA, nem password spraying ou enumeração de usuários em SMB. Esses cenários são tratados como estudo teórico; não há evidências de senhas descobertas. O foco prático foi reconhecer a superfície de autenticação e compreender como configurações de rede, protocolos legados e permissões podem aumentar os riscos de segurança.

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)

Todos os testes foram limitados ao ambiente virtual de treinamento.
