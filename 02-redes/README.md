# 02 — Redes

## Objetivo

Entender como dispositivos se comunicam em uma rede local e pela internet, reconhecer os principais endereços e serviços envolvidos e observar a configuração de rede da própria máquina com segurança.

## Público Recomendado

Iniciantes que já conhecem fundamentos de TI e querem compreender tráfego, endereçamento e serviços de rede.

## Pré-Requisitos

- Ter concluído ou conhecer os temas de [01 — Fundamentos de TI](../01-fundamentos-de-ti/README.md).
- Saber abrir um terminal e executar comandos com orientação.
- Ter um computador ou simulador no qual seja permitido praticar.

## Ordem de Estudo

1. Rede local e internet.
2. Interfaces de rede e endereço MAC.
3. Endereço IP: IPv4 e noções de IPv6.
4. Máscara ou prefixo de rede e gateway padrão.
5. DHCP e DNS.
6. TCP, UDP e portas.
7. Roteamento e NAT.
8. Firewall e segmentação.
9. Modelos TCP/IP e OSI.
10. Diagnóstico básico da própria máquina.

## Conteúdos

### Rede Local e Internet

Uma rede conecta dispositivos para que eles troquem dados e compartilhem serviços. Uma rede local, ou LAN, cobre um espaço limitado, como uma casa, escola ou escritório. A internet interliga muitas redes e permite que dados cheguem a serviços fora da rede local.

Hosts são os dispositivos que enviam ou recebem dados, como computadores e celulares. Switches conectam dispositivos dentro de uma rede local. Pontos de acesso conectam dispositivos por Wi-Fi. Roteadores encaminham dados entre redes diferentes.

### Interfaces, MAC e IP

Uma interface de rede é o ponto pelo qual um dispositivo se conecta, por cabo, Wi-Fi ou virtualmente. Cada interface possui configurações próprias.

O endereço MAC identifica uma interface no enlace local. Ele ajuda na entrega de dados dentro da rede local, mas normalmente não é usado para atravessar a internet.

O endereço IP identifica uma interface em uma rede e permite a comunicação entre redes. O IPv4 usa endereços como `192.0.2.10`; o IPv6 usa endereços mais longos, como `2001:db8::10`. Esses exemplos pertencem a faixas reservadas para documentação e não representam a configuração que o estudante deve usar.

### Máscara, Prefixo e Gateway

A máscara de rede no IPv4, ou o tamanho do prefixo em IPv4 e IPv6, indica qual parte do endereço identifica a rede. Por exemplo, `/24` representa um prefixo com 24 bits. Neste momento, basta compreender que o prefixo ajuda o computador a decidir se o destino está na rede local ou em outra rede.

O gateway padrão costuma ser o roteador para o qual a máquina envia dados destinados a outras redes. Sem uma rota adequada até um gateway, a máquina pode se comunicar localmente, mas não alcançar destinos externos.

### DHCP e DNS

O DHCP pode fornecer automaticamente endereço IP, prefixo ou máscara, gateway e servidores DNS a um dispositivo. Sem DHCP, essas informações precisam ser configuradas por outro meio.

O [DNS](../GLOSSARY.md#dns) traduz nomes, como `example.com`, em endereços IP. Ele responde onde um serviço pode ser encontrado; não transporta o conteúdo da página.

### TCP, UDP e Portas

TCP e UDP são protocolos de transporte. O TCP estabelece uma comunicação e controla entrega e ordem dos dados. O UDP envia datagramas com menos controle, o que reduz a sobrecarga e atende a outros tipos de aplicação.

Portas são números usados para encaminhar a comunicação ao serviço correto em um host. Um endereço IP identifica a interface de destino; a porta ajuda a identificar a aplicação ou o serviço. O [HTTP](../GLOSSARY.md#http), por exemplo, usa TCP em sua forma tradicional, enquanto versões mais recentes podem usar outros transportes.

### Roteamento, NAT e Firewall

Roteamento é a escolha do próximo caminho que um pacote seguirá até o destino. Cada máquina possui uma tabela de rotas, e roteadores conectam os caminhos entre redes.

NAT traduz endereços durante a passagem por um dispositivo de rede. Em redes domésticas, é comum que vários dispositivos com endereços privados compartilhem um endereço público, mas NAT não substitui um firewall.

Um firewall aplica regras para permitir ou bloquear comunicações. Segmentação divide uma rede em partes para controlar fluxos e reduzir a exposição entre grupos de dispositivos.

### Modelos TCP/IP e OSI

Os modelos TCP/IP e OSI organizam a comunicação em camadas. Eles ajudam a separar responsabilidades e a localizar problemas. Para esta trilha, use-os como mapas conceituais: aplicação gera os dados, transporte organiza a comunicação, rede encaminha pacotes e as camadas de acesso entregam dados no meio local. Não é necessário memorizar todos os detalhes antes de praticar.

## Recursos Sugeridos

Condições de acesso, idioma, planos e conteúdo podem mudar. Consulte a página oficial de cada recurso antes de iniciar.

### Cisco Networking Basics

Link: <https://www.netacad.com/courses/networking-basics>

O que ensina: fundamentos de redes, dispositivos, endereçamento e conectividade.

Indicado para: quem precisa de base estruturada.

Quando usar: durante esta trilha.

Exercício depois: desenhe uma rede simples com computador, roteador, DNS e servidor web.

### Cisco Packet Tracer

Link: <https://www.netacad.com/cisco-packet-tracer>

O que ensina: simulação de redes em ambiente controlado.

Indicado para: praticar topologias sem mexer em redes reais.

Quando usar: depois de aprender IP, portas e roteamento básico.

Exercício depois: monte uma topologia simples com dois hosts e um switch.

### TryHackMe Pre Security

Link: <https://tryhackme.com/path/outline/presecurity>

O que ensina: fundamentos de rede e web em contexto de segurança.

Indicado para: reforçar conceitos com prática guiada.

Quando usar: após estudar OSI e TCP/IP.

Exercício depois: explique a diferença entre DNS e HTTP.

## Checkpoint prático

Execute apenas os comandos da coluna correspondente ao seu sistema. Eles consultam a configuração da própria máquina e não exigem privilégios administrativos na configuração padrão.

| Observação | Windows | Linux |
| --- | --- | --- |
| Listar interfaces e endereços IP | `ipconfig` | `ip address` |
| Identificar o gateway padrão | `ipconfig` | `ip route` |
| Testar o loopback IPv4 | `ping -n 4 127.0.0.1` | `ping -c 4 127.0.0.1` |
| Consultar um domínio reservado para exemplos | `nslookup example.com` | `dig example.com` ou `nslookup example.com` |
| Observar a tabela de rotas local | `route print` | `ip route` |

Registre em suas anotações:

- O nome de uma interface de rede encontrada.
- Se a interface possui endereço IPv4, IPv6 ou ambos.
- O prefixo ou a máscara e o gateway padrão, sem publicar os valores.
- Se o teste de loopback recebeu as quatro respostas.
- Um endereço retornado pela consulta DNS e a rota padrão observada, sem publicar dados que identifiquem sua rede.

O endereço de loopback representa a própria máquina. O teste confirma o funcionamento local da pilha de rede; ele não testa o roteador nem a internet. Se um comando não estiver instalado, registre isso como observação e siga adiante — não é necessário instalar ferramentas ou alterar o sistema para concluir o checkpoint.

## Exercícios Complementares

- Desenhe uma rede doméstica fictícia, identificando hosts, ponto de acesso, roteador e internet.
- Monte em um simulador uma topologia com dois hosts e um switch, configure endereços reservados para laboratório e teste a conectividade dentro da simulação.
- Explique, com um diagrama, o caminho entre um navegador, o DNS, o gateway e um servidor web.

## Perguntas de reflexão

- Como a máquina decide se um destino está na rede local ou deve ser enviado ao gateway?
- Qual é a diferença entre o papel do DNS e o papel do DHCP?
- Por que um endereço IP e uma porta são necessários para entregar dados a um serviço?
- O que o teste de loopback confirma e o que ele não confirma?
- Em que ponto do caminho um firewall pode permitir ou bloquear uma comunicação?

## Checklist de conclusão

- [ ] Consigo diferenciar rede local e internet.
- [ ] Consigo explicar, sem decorar formatos, os papéis de IPv4, IPv6, MAC, máscara ou prefixo e gateway.
- [ ] Consigo diferenciar DNS de DHCP e TCP de UDP.
- [ ] Entendo a função de portas, roteamento, NAT e firewall.
- [ ] Entendo TCP/IP e OSI como modelos em camadas.
- [ ] Identifiquei interfaces, configuração IP, loopback e rotas apenas na minha máquina.
- [ ] Registrei minhas observações sem expor dados da minha rede.

## Resultado Esperado

Você deve conseguir explicar, em alto nível, como dados percorrem uma rede local e chegam a outra rede, descrever como uma página web é acessada e usar ferramentas básicas para observar a configuração da própria máquina.

## Próximo Passo

Com a checklist concluída, siga para [03 — Linux](../03-linux/README.md). Nessa trilha, você praticará terminal e ferramentas de rede no [Linux](../GLOSSARY.md#linux), preparando a progressão posterior para Git/GitHub e fundamentos de cibersegurança.

## Aviso Ético

Todos os exercícios desta trilha são educacionais e usam somente a máquina do estudante ou um simulador como ambiente de observação. A consulta a `example.com` serve apenas para observar uma resolução DNS comum. Não faça varreduras, capturas ou testes em redes públicas ou de terceiros. Não publique endereços, rotas ou outras informações que possam identificar sua rede.
