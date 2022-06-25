
**Teste de mutação testa outras possibilidades que eu não estou testando no teste convencional**


### Exemplo prático em go:

```go

func Withdraw(amount float64, balance float64) float64 {
   if (amount < balance) { //falha de código -> correto amount <= balance
       return balance - amount
   }
   return balance
}
```

```go
# test

func TestWithdraw(t *testing.T) {
    balance := 1000.0
    
    //possiblidade 1: 
    result := Withdraw(100, balance)
    if result != 900 {
       t.Errorf("Withdraw(100, 1000) = %f; want 900", result)
    }

    //possiblidade 2: 
    result := Withdraw(1004, balance)
    if result != 1000.0 {
       t.Errorf("Expecting 1000")
    }

    //possiblidade 3: 
    result := Withdraw(1000, balance)
    if result != 0 {
       t.Errorf("Expecting 0")
    }
}
```

