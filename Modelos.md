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
> - accountPlan -> **Fk para classe AccountPlan** 
> - sourceAccount -> **Fk para classe Account** 
> - destinationAccount -> **Fk para classe Account** 
> - data :**LocalDate**
> - valor :**Double**