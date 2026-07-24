def convert(summ, kurs):

    valyuta = {
        "USD": 12500.78,
        "EUR": 13800.87,
        "RUB": 140.50,
        "CNY": 1770.00,
        "KZT": 26.00,
        "TRY": 380.00,
        "AED": 3500.00,
        "GBP": 16500.00,
        "JPY": 82.00,
        "CHF": 14600.00
    }

    if kurs not in valyuta:
        return "Bunday valyuta mavjud emas!"

    result = summ - (summ / 100)

    if kurs == "USD":
        print(valyuta["USD"])
        print(f"{result} ==> {round(result / valyuta['USD'], 3)} USD")
        return "DONE !!!"

    if kurs == "EUR":
        print(valyuta["EUR"])
        print(f"{result} ==> {round(result / valyuta['EUR'], 3)} EUR")
        return "DONE !!!"

    if kurs == "RUB":
        print(valyuta["RUB"])
        print(f"{result} ==> {round(result / valyuta['RUB'], 3)} RUB")
        return "DONE !!!"

    if kurs == "CNY":
        print(valyuta["CNY"])
        print(f"{result} ==> {round(result / valyuta['CNY'], 3)} CNY")
        return "DONE !!!"

    if kurs == "KZT":
        print(valyuta["KZT"])
        print(f"{result} ==> {round(result / valyuta['KZT'], 3)} KZT")
        return "DONE !!!"

    if kurs == "TRY":
        print(valyuta["TRY"])
        print(f"{result} ==> {round(result / valyuta['TRY'], 3)} TRY")
        return "DONE !!!"

    if kurs == "AED":
        print(valyuta["AED"])
        print(f"{result} ==> {round(result / valyuta['AED'], 3)} AED")
        return "DONE !!!"

    if kurs == "GBP":
        print(valyuta["GBP"])
        print(f"{result} ==> {round(result / valyuta['GBP'], 3)} GBP")
        return "DONE !!!"

    if kurs == "JPY":
        print(valyuta["JPY"])
        print(f"{result} ==> {round(result / valyuta['JPY'], 3)} JPY")
        return "DONE !!!"

    if kurs == "CHF":
        print(valyuta["CHF"])
        print(f"{result} ==> {round(result / valyuta['CHF'], 3)} CHF")
        return "DONE !!!"


# Misol
print(convert(1000000, "USD"))
print(convert(1000000, "EUR"))
print(convert(1000000, "RUB"))
print(convert(1000000, "CNY"))
print(convert(1000000, "KZT"))
print(convert(1000000, "TRY"))
print(convert(1000000, "AED"))
print(convert(1000000, "GBP"))
print(convert(1000000, "JPY"))
print(convert(1000000, "CHF"))
