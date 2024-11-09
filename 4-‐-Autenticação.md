## RELATÓRIO

Com os estados da tela de Login definidos na atividade 2.2, criamos uma função de verificação de credenciais na `LoginViewModel`, essa função é responsável por verificar o valor atual da tela, com o valor definido no `PreferencesViewModel`. Caso os valores sejam correspondentes, o usuário é encaminhado para a próxima tela.

```kotlin
    fun checkCredentials(
        context: Context,
        navigateToList: () -> Unit,
        savedLogin: String,
        savedPassword: String
    ) {
        val login = viewState.login
        val senha = viewState.senha

        if (login == savedLogin && senha == savedPassword) {
            navigateToList()
            println("Entrei")
        } else {
            Toast.makeText(context, "Login/Senha inválidos", Toast.LENGTH_SHORT).show()
        }
    }
```

Para utilizar essa função, instanciamos os ViewModels no `Login.kt` da seguinte maneira:

```kotlin
    loginViewModel: LoginViewModel = hiltViewModel(),
    preferencesViewModel: PreferencesViewModel = hiltViewModel()
```

E a verificação dos valores é feita no seguinte trecho de código do `Login.kt`:

```kotlin
Button(
    onClick = {
        // Chama a função checkCredentials do loginViewModel quando o botão é clicado
        loginViewModel.checkCredentials(
            context,                      
            navigateToList,              
            savedLogin = preferencesViewModel.preferencesState.login,     // Obtém o login salvo das preferências do usuário
            savedPassword = preferencesViewModel.preferencesState.password // Obtém a senha salva das preferências do usuário
        )
    },
```

## DEMONSTRAÇÃO

<img src="https://github.com/user-attachments/assets/75cef24f-9e9e-4edf-bb52-01d77fbe1e04" alt="demonstracao" width="350"/>



## DÚVIDAS E SOLUÇÕES

Não houve nenhuma dúvida

## RESPONSÁVEIS

- Alcir Héber
- Guilherme Silveira
