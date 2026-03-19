# Aula 01
### **Diagrama de Sequência do Projeto**
```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as App (FrontEnd)
    participant B as BackEnd
    participant D as Banco de Dados
    U->>A: Clica em "Escolher Endereço"
    A->>B: Solicita endereços (latitude/longitude atual)
    B->>D: Consulta endereços cadastrados
    D-->>B: Retorna lista de endereços
    Note over B: Calcula distâncias em KM
    B-->>A: Retorna lista de endereços + distâncias
    A-->>U: Exibe lista de endereços com KM
