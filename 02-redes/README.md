# 02 — Redes

## Objetivo

Entender como dispositivos se comunicam, como dados trafegam e quais conceitos aparecem em segurança de redes.

## Público Recomendado

Iniciantes que já conhecem fundamentos de TI e querem compreender tráfego, endereçamento e serviços de rede.

## Pré-Requisitos

- Fundamentos de TI.
- Noção de terminal.
- Curiosidade para desenhar fluxos.

## Ordem de Estudo

1. O que é uma rede.
2. IP, portas e protocolos.
3. Modelo OSI e TCP/IP.
4. DNS, HTTP e HTTPS.
5. LAN, roteamento e NAT.
6. Sub-redes.
7. Captura e análise básica de pacotes.

## Conteúdos

- Cliente, servidor e serviço.
- IPv4 e noções de IPv6.
- TCP e UDP.
- DNS.
- HTTP headers.
- Firewall e segmentação.
- Conceitos de logs de rede.

## Recursos Gratuitos ou Acessíveis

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

Quando usar: após estudar OSI/TCP-IP.

Exercício depois: explique a diferença entre DNS e HTTP.

## Exercícios

- Descubra o IP local da sua máquina.
- Faça `ping` para um endereço conhecido.
- Use `nslookup` ou ferramenta equivalente para consultar DNS.
- Abra as ferramentas de desenvolvedor do navegador e observe uma requisição HTTP.
- Desenhe o caminho entre navegador, DNS e servidor.

## Resultado Esperado

Você deve conseguir explicar, em alto nível, como uma página web é acessada e quais pontos podem gerar logs e alertas.

## Próximos Passos

Siga para [03 — Linux](../03-linux/README.md).

## Aviso Ético

Não faça varreduras em redes públicas ou de terceiros. Use apenas sua máquina, laboratórios, simuladores ou ambientes autorizados.
