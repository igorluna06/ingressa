# Ingressa

Plataforma de venda de ingressos com reserva de assentos em tempo real.

> Em desenvolvimento. Início: 30/11/2026.

## O problema
Em vendas de ingressos, várias pessoas tentam comprar o mesmo assento ao mesmo tempo, o pagamento não pode ser cobrado duas vezes e o sistema precisa aguentar picos de acesso. O Ingressa resolve esses problemas no backend.

## Funcionalidades planejadas
- Organizador cria eventos, setores e assentos
- Cliente reserva um assento por 10 minutos, sem risco de venda duplicada
- Pagamento simulado com chave de idempotência
- Ingresso com QR code enviado por e-mail e check-in na entrada
- Relatório de vendas por setor e por dia

## Stack
Java 21 · Spring Boot · Spring Data JPA · Spring Security · PostgreSQL · Flyway · Redis · RabbitMQ · JUnit 5 · Testcontainers · Docker · GitHub Actions

## Como rodar
(em breve: `docker compose up`)