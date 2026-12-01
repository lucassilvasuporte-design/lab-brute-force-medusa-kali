Laboratório de Força Bruta com Medusa e Kali Linux
📌 Sobre o projeto
Este projeto documenta um laboratório educacional de Segurança da Informação para estudo de ataques de força bruta em um ambiente controlado.

O laboratório utiliza o Kali Linux como máquina de testes e o Metasploitable 2 como máquina intencionalmente vulnerável, permitindo compreender na prática os riscos relacionados a credenciais fracas e tentativas automatizadas de autenticação.

🎯 Objetivos
Configurar um laboratório isolado de segurança;
Identificar portas e serviços disponíveis no alvo;
Realizar enumeração do serviço SMB;
Criar wordlists de usuários e senhas para laboratório;
Utilizar o Medusa para testes controlados de autenticação;
Validar os resultados obtidos;
Analisar medidas de detecção e mitigação.

🧪 Ambiente
Componente	Finalidade
Kali Linux	Máquina utilizada para os testes
Metasploitable 2	Máquina vulnerável utilizada como alvo
Medusa	Testes automatizados de autenticação
Nmap	Identificação de portas e serviços
SMB	Serviço analisado no laboratório

🗺️ Topologia
┌──────────────────┐
│    Kali Linux    │
│ Máquina de teste │
└────────┬─────────┘
         │
         │ Rede isolada
         │
┌────────▼─────────┐
│ Metasploitable 2 │
│ Máquina          │
│ vulnerável       │
└──────────────────┘
🔎 Etapas do laboratório
1. Preparação do ambiente
Configuração do Kali Linux e Metasploitable 2 em uma rede virtual isolada.

2. Reconhecimento
Identificação do endereço IP e validação da comunicação entre as máquinas.

3. Enumeração
Utilização do Nmap para identificação das portas e serviços disponíveis no Metasploitable 2.

4. Análise do SMB
Identificação e análise do serviço SMB disponível no ambiente vulnerável.

5. Criação das Wordlists
Criação de listas controladas de usuários e senhas exclusivamente para utilização dentro do laboratório.

6. Teste com Medusa
Utilização do Medusa para simular tentativas automatizadas de autenticação contra o serviço SMB do Metasploitable 2.

7. Validação
Validação dos resultados obtidos durante o laboratório e análise dos riscos relacionados ao uso de credenciais fracas.

🛡️ Medidas de mitigação
Algumas medidas importantes contra ataques de força bruta incluem:

Utilização de senhas fortes;
Implementação de MFA;
Políticas de bloqueio após sucessivas tentativas;
Monitoramento de falhas de autenticação;
Segmentação de rede;
Restrição de acesso ao SMB;
Desativação de protocolos legados;
Atualização contínua dos sistemas;
Utilização de soluções EDR/XDR.

📸 Evidências
As evidências coletadas durante a execução do laboratório serão adicionadas ao repositório conforme o avanço dos testes.

⚠️ Aviso
Este projeto possui finalidade exclusivamente educacional.

Todos os testes devem ser realizados em ambiente controlado, isolado e intencionalmente vulnerável. As técnicas apresentadas não devem ser utilizadas contra sistemas sem autorização.
