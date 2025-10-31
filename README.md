"""
ماشین حساب گرافیکی کامل با پایتون (Tkinter)
ساخته شده توسط برنامه‌نویسی الهام‌گرفته از آموزش‌های ریاضی و هوش مصنوعی.
"""

import tkinter as tk
import math

class Calculator:
    def __init__(self, root):
        self.root = root
        self.root.title("ماشین حساب هوشمند")
        self.root.geometry("400x600")
        self.root.resizable(False, False)
        self.expression = ""
        self.history = []

        # نمایشگر
        self.input_text = tk.StringVar()
        input_frame = tk.Frame(self.root, bg="#222")
        input_frame.pack(expand=True, fill="both")

        input_field = tk.Entry(
            input_frame, font=("Arial", 24), textvariable=self.input_text,
            justify="right", bg="#222", fg="#00FF99", bd=0
        )
        input_field.pack(expand=True, fill="both", ipadx=8, ipady=20)

        # دکمه‌ها
        button_frame = tk.Frame(self.root, bg="#111")
        button_frame.pack(expand=True, fill="both")

        buttons = [
            ["C", "⌫", "%", "/"],
            ["7", "8", "9", "*"],
            ["4", "5", "6", "-"],
            ["1", "2", "3", "+"],
            ["0", ".", "=", "√"],
            ["sin", "cos", "tan", "x²"],
            ["log", "(", ")", "Hist"]
        ]

        for row in buttons:
            row_frame = tk.Frame(button_frame, bg="#111")
            row_frame.pack(expand=True, fill="both")
            for btn_text in row:
                btn = tk.Button(
                    row_frame, text=btn_text, font=("Arial", 18),
                    relief="flat", bg="#333", fg="white",
                    activebackground="#00FF99", activeforeground="black",
                    command=lambda x=btn_text: self.on_button_click(x)
                )
                btn.pack(side="left", expand=True, fill="both", padx=2, pady=2)

    def on_button_click(self, char):
        if char == "C":
            self.expression = ""
        elif char == "⌫":
            self.expression = self.expression[:-1]
        elif char == "=":
            try:
                result = str(eval(self.parse_expression(self.expression)))
                self.history.append(f"{self.expression} = {result}")
                self.expression = result
            except:
                self.expression = "خطا!"
        elif char == "√":
            try:
                value = float(eval(self.parse_expression(self.expression)))
                self.expression = str(math.sqrt(value))
            except:
                self.expression = "خطا!"
        elif char == "x²":
            try:
                value = float(eval(self.parse_expression(self.expression)))
                self.expression = str(value ** 2)
            except:
                self.expression = "خطا!"
        elif char == "sin":
            self.apply_function(math.sin)
        elif char == "cos":
            self.apply_function(math.cos)
        elif char == "tan":
            self.apply_function(math.tan)
        elif char == "log":
            self.apply_function(math.log10)
        elif char == "Hist":
            self.show_history()
        else:
            self.expression += str(char)

        self.input_text.set(self.expression)

    def parse_expression(self, expr):
        return expr.replace("^", "**").replace("%", "/100")

    def apply_function(self, func):
        try:
            value = float(eval(self.parse_expression(self.expression)))
            self.expression = str(func(math.radians(value)))
        except:
            self.expression = "خطا!"

    def show_history(self):
        hist_win = tk.Toplevel(self.root)
        hist_win.title("تاریخچه محاسبات")
        hist_win.geometry("350x400")
        hist_box = tk.Text(hist_win, font=("Arial", 14), bg="#111", fg="#00FF99")
        hist_box.pack(expand=True, fill="both")
        for item in self.history[-50:]:
            hist_box.insert(tk.END, item + "\n")
        hist_box.config(state="disabled")

if __name__ == "__main__":
    root = tk.Tk()
    Calculator(root)
    root.mainloop()
