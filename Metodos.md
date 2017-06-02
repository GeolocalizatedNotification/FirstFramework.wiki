### Introdução 

A seguir, encontram-se descrições de como utilizar, assim como uma breve descrição dos métodos a serem implementados. A utilização destes métodos devem ser feita em alguma das controllers do UIKIT. Para utilizar alguma destas configurações como default, utiliza dentro do método: 



## Status Bar

### 1. Configurar cor na status bar

Método: setStatusBarColor(color: UIColor) 

Exemplo:

    let color = UIColor.cyan

    setStatusBarColor(color: color)


### 2. Configurar text na status bar para branco e preto 

Métodos: setStatusBarTextColorToBlack() e setStatusBarTextColorToWhite()

Exemplo: 

    setStatusBarTextColorToBlack()
    setStatusBarTextColorToWhite()

## Configurar Navigation Controller


### Configurar a cor de plano de fundo, ícone e cor de texto

Método: navigationControllerProperties(color: UIColor, textColor: UIColor, iconColor: UIColor)


Exemplo: 
   
    let textColor = UIColor.black
    let iconColor = UIColor.cyan
    let navigationControllerColor = UIColor.gray

    navigationControllerProperties(color: navigationControllerColor, textColor: textColor, iconColor: iconColor)

### Configurar apenas o plano de fundo

Métodos: navigationControllerColor(color: UIColor)

Exemplo:

let navigationControllerColor = UIColor.gray

    navigationControllerColor(color: navigationControllerColor)


### Configurar apenas a cor do texto da Navbar

Método: textColorToNavbar(color: UIColor)  

Exemplo  


    let textColor = UIColor.black
    textColorToNavbar(color: textColor)

### Configurar apenas os ícones da Navbar

Método: iconColorToNavbar(color: UIColor)