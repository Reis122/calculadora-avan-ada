
operacoes = (
    "LISTA DE OPERAÇÕES\n"
    "\n"
    "+  = Adição\n"
    "-  = Subtração\n"
    "/  = Divisão\n"
    "*  = Multiplicação\n"
    "%  = Porcentagem\n"
    "** = Potenciação"
)

calcular = input("Calculadora: quer ver a lista de operações? (sim/não): ")

print("")

if calcular.lower() == "sim":
    print(operacoes)
    print("")

while True:
    print("")

    numero1 = float(input("Primeiro número: "))
    equacao = input("Escolha uma equação: ")
    numero2 = float(input("Segundo número: "))

    print("")

    if equacao == "+":
        print(f"O resultado é {numero1 + numero2}")

    elif equacao == "-":
        print(f"O resultado é {numero1 - numero2}")

    elif equacao == "*":
        print(f"O resultado é {numero1 * numero2}")

    elif equacao == "/":
        if numero2 != 0:
            print(f"O resultado é {numero1 / numero2}")
            print(f"Resultado arredondado: {numero1 / numero2:.2f}")
        else:
            print("ERRO: não é possível dividir por zero.")

    elif equacao == "%":
        porcentagem = (numero1 * numero2) / 100

        print(f"O resultado é {porcentagem}")

        print("")
        desconto = input("É desconto? (sim/não): ")

        if desconto.lower() == "sim":
            numero3 = float(input("Número para descontar: "))
            print("")
            print(f"O resultado é {numero3 - porcentagem}")

    elif equacao == "**":
        print(f"O resultado é {numero1 ** numero2}")

    else:
        print("ERRO: coloque a operação correta.")
        print("")
