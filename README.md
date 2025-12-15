import tkinter as tk

def click(valor):
    entrada.insert(tk.END, valor)

def borrar():
    entrada.delete(0, tk.END)

def resultado():
    try:
        res = eval(entrada.get())
        borrar()
        entrada.insert(0, res)
    except:
        borrar()
        entrada.insert(0, "Error")

# Ventana
ventana = tk.Tk()
ventana.title("Calculadora")
ventana.geometry("250x300")

# Entrada
entrada = tk.Entry(ventana, font=("Arial", 18), justify="right")
entrada.pack(fill="x", padx=10, pady=10)

# Botones
botones = [
    "7", "8", "9", "+",
    "4", "5", "6", "-",
    "1", "2", "3", "*",
    "0", ".", "=", "/"
]

marco = tk.Frame(ventana)
marco.pack()

fila = 0
col = 0

for b in botones:
    if b == "=":
        accion = resultado
    else:
        accion = lambda x=b: click(x)

    tk.Button(
        marco,
        text=b,
        width=5,
        height=2,
        command=accion
    ).grid(row=fila, column=col)

    col += 1
    if col == 4:
        col = 0
        fila += 1

# Botón borrar
tk.Button(
    ventana,
    text="C",
    width=20,
    command=borrar
).pack(pady=5)

ventana.mainloop()
