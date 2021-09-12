# how to make a digital clock
from Tkinter import*
import time # using import time

root= Tk()
root.geometry("400x400") # fix the length and width of watch
root.config(bg='green')

def update():
    clock.config(text=time.strftime("%I:%M:%S"))
    clock.after(1000,update)
clock=Label(root,background='red',foreground='black',font=('arial',40,'bold'))
clock.pack()
update()
root.title('clock')
root.mainloop()