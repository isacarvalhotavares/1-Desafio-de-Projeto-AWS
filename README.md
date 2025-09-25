# 📌 Desafio de Projeto 1 - AWS  

Este repositório faz parte do **1º Desafio de Projeto** do **Santander Code Girls 2025**, realizado em parceria com a **DIO**.  

👩‍💻 Meu nome é **Isadora Carvalho Tavares** e aqui compartilho meus estudos e práticas sobre **gerenciamento de instâncias EC2 na AWS**.  

---

## 🚀 Instâncias EC2 na AWS  

### O que é Amazon EC2?  

O **Amazon EC2 (Elastic Compute Cloud)** é um serviço de **máquinas virtuais** na nuvem. Ele funciona como um servidor físico, mas com vantagens da virtualização:  

- Sem necessidade de comprar/manter hardware físico.  
- Escalabilidade sob demanda (aumentar ou reduzir recursos conforme o uso).  
- Redução de custos operacionais.  

O EC2 faz parte do modelo **IaaS (Infrastructure as a Service)**, onde:  

- **AWS** gerencia toda a infraestrutura.  
- **Usuário** é responsável pelo sistema operacional, aplicações e dados.  

---

### Tipos de instâncias  

As instâncias são divididas em **famílias**, de acordo com seu objetivo (cálculo, memória, rede etc.). Cada família possui diferentes tamanhos e gerações.  

Diferentes instâncias têm diferentes nomenclaturas já que cada parte significa algo sobre ela.  

<img width="882" height="620" alt="image" src="https://github.com/user-attachments/assets/1c66d142-fb5f-48bb-97e2-9e1f6f9fe9ec" />

---

### Boas práticas de uso visando otimização de recursos 

- **Desligar instâncias não utilizadas** (manual ou com automação).  
- **Remover recursos ociosos**.  
- **Escalar verticalmente** (mudar tamanho da instância) ou **horizontalmente** (adicionar mais instâncias).  
- **Escolher o tipo de instância adequado**:  
  - **On-Demand**: paga por hora/uso. Flexível, mas mais caro.  
  - **Reservadas**: desconto, mas exige compromisso de 1 ou 3 anos.  
  - **Spot**: até 90% mais baratas, mas podem ser interrompidas com aviso de 2 minutos.  

🔗 [AWS Pricing Calculator](https://calculator.aws/#/) — para estimar custos.  

---

## 💾 Armazenamento na Nuvem  

### Amazon EBS (Elastic Block Store)  

- **Armazenamento em blocos**, semelhante a um HD externo.  
- Associado a uma instância EC2.  
- Alta confiabilidade e desempenho.  
- Indicado para armazenamento persistente de dados.  

---

### Amazon S3 (Simple Storage Service)  

- **Armazenamento em objetos** (arquivos, imagens, backups etc.).  
- Altamente escalável.  
- Disponibilidade de **99,999999999% (11 9’s)**.  
- SLA de **99,9%**.  
- Diferentes **classes de armazenamento**, conforme frequência de acesso:  
  - **Standard** → acesso frequente.  
  - **Infrequent Access (IA)** → dados pouco acessados.  
  - **Glacier** → arquivamento de longo prazo, baixo custo.   

---

## 🛠️ Gerenciamento de Instâncias  

### AMI (Amazon Machine Image)  

- Imagem de máquina que serve como “molde” para criar novas instâncias.  
- Pode ser pública (AWS) ou privada (usuário).  
- Contém sistema operacional, aplicações e configurações.  

---

### Snapshots EBS  

- Backup pontual de volumes **EBS**.  
- Permite restaurar dados em caso de falhas.  
- Útil em ambientes de produção, garantindo **durabilidade dos dados**.  

---

## 🗂️ Diagramas de Arquitetura  

Para visualizar a integração entre os recursos da AWS, utilizei **diagramas no draw.io**.  

Eles mostram de forma clara como instâncias EC2, EBS, S3, AMI e Snapshots podem se relacionar em diferentes cenários:  

- 🚀 **Criação de instâncias com AMI**

<img width="791" height="521" alt="Diagrama AMI drawio" src="https://github.com/user-attachments/assets/bfa32a26-8b1b-461d-beae-0757981de642" />

- 💾 **Backup de dados com Snapshots**

<img width="811" height="561" alt="Diagrama SnapShot drawio" src="https://github.com/user-attachments/assets/3ddd3209-2a61-4327-8e37-986cab4671a7" />

- ☁️ **Integração entre EC2 + EBS + S3**

<img width="891" height="712" alt="Diagrama EC2 - EBS - S3 - AMI - SnapShot drawio" src="https://github.com/user-attachments/assets/d2a121ad-ffad-4ff5-bd7f-e1848c17e873" />
