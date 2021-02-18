# Modelos (models)



### Usuario (User)
> **Atributos**
> *  id :**Integer**
> *  cpf :**String**
> *  login :**String**    
> *  nome :**String**     
> *  senha :**String**    
> *  telefone :**String** 



***



### Conta

> **Atributos**
> - id :**Integer**
> - tipo :**String**
> - numero :**String**
> - saldo :**Double**
> - descricao :**String**
> - usuario_id -> **Fk para classe Usuario** 

***

### Plano de Conta (AccountPlan)

> **Atributos**
> - id :**Integer**
> - usuario_id -> **Fk para classe User** 
> - descricao :**String**


***


### Lançamentos (Transactions)

> **Atributos**
> - id :**Integer**
> - id_plano_conta -> **Fk para classe AccountPlan** 
> - id_conta_origem -> **Fk para classe Account** 
> - id_conta_destino -> **Fk para classe Account** 
> - data :**LocalDate**
> - valor :**Double**