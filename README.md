# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
**Data:** 02/01/2026  
**Empresa:** TEUTO Industries  
**Responsável:** Jeverson Borges

## Introdução
Este relatório apresenta o processo de implementação de três serviços AWS na empresa TEUTO Industries, conduzido por Jeverson Borges. O objetivo principal foi identificar e aplicar soluções em nuvem capazes de reduzir custos operacionais, melhorar a eficiência e otimizar o uso de recursos tecnológicos da organização.

## Serviços Implementados
- Amazon S3 – Armazenamento de dados
- AWS Lambda – Processamento e automação ETL
- Amazon DynamoDB – Banco de dados NoSQL em tempo real
- Amazon QuickSight – Dashboards e análises
- Amazon SNS – Alertas automáticos


# 💊 Redução de Custos em Farmácia com AWS

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![Markdown](https://img.shields.io/badge/Markdown-Ready-blue)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

Este projeto apresenta uma arquitetura em nuvem utilizando serviços AWS para reduzir custos operacionais em uma farmácia, automatizar processos e melhorar o controle de estoque.

## 🚀 Serviços Utilizados
- Amazon S3
- AWS Lambda
- Amazon DynamoDB
- Amazon QuickSight
- Amazon SNS

## 📊 Arquitetura da Solução

```mermaid
flowchart LR
    S3[Amazon S3] --> Lambda[AWS Lambda]
    Lambda --> DynamoDB[Amazon DynamoDB]
    DynamoDB --> QuickSight[Amazon QuickSight]
    Lambda --> SNS[Amazon SNS]
