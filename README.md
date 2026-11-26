# poooo.
import tkinter as tk
from tkinter import ttk, messagebox

# ================= MODELO =================
class Task:
    def __init__(self, id, titulo, descripcion):
        self.id = id
        self.titulo = titulo
        self.descripcion = descripcion

# ================= REPOSITORY =================
class TaskRepository:
    def __init__(self):
        self._tasks = []
        self._next_id = 1
        self.create("Estudiar POO", "Repasar clases y objetos")
        self.create("Hacer proyecto", "Terminar Treeview con Tkinter")

    def get_all(self):
        return self._tasks

    def create(self, titulo, descripcion):
        task = Task(self._next_id, titulo, descripcion)
        self._tasks.append(task)
        self._next_id += 1
        return task

# ================= SERVICE =================
class TaskService:
    def __init__(self, repository):
        self.repository = repository

    def get_all_tasks(self):
        return self.repository.get_all()

    def create_task(self, titulo, descripcion):
        titulo = titulo.strip()
        descripcion = descripcion.strip()

        if not titulo:
            raise ValueError("El título no puede estar vacío")

        if not descripcion:
            descripcion = "Sin descripción"

        return self.repository.create(titulo, descripcion)

# ================= UI / AppWindow =================
class AppWindow(tk.Tk):
    def __init__(self, service):
        super().__init__()
        self.service = service
        self.title("Gestión de Tareas - POO + Tkinter")
        self.geometry("650x450")
        self.resizable(False, False)
        self.create_widgets()
        self.load_tasks()

    def create_widgets(self):
        form_frame = tk.Frame(self, padx=10, pady=10)
        form_frame.pack(fill="x")

        tk.Label(form_frame, text="Título:").grid(row=0, column=0, sticky="w", pady=3)
        self.entry_titulo = tk.Entry(form_frame, width=50)
        self.entry_titulo.grid(row=0, column=1, pady=3)

        tk.Label(form_frame, text="Descripción:").grid(row=1, column=0, sticky="w", pady=3)
        self.entry_descripcion = tk.Entry(form_frame, width=50)
        self.entry_descripcion.grid(row=1, column=1, pady=3)

        btn_crear = tk.Button(
            form_frame,
            text="Crear Tarea",
            bg="#2E86C1",
            fg="white",
            font=("Arial", 10, "bold"),
            command=self.on_create_click
        )
        btn_crear.grid(row=2, column=1, sticky="e", pady=10)

        columns = ("id", "titulo", "descripcion")
        self.tree = ttk.Treeview(self, columns=columns, show="headings")

        self.tree.heading("id", text="ID")
        self.tree.heading("titulo", text="Título")
        self.tree.heading("descripcion", text="Descripción")

        self.tree.column("id", width=50, anchor="center")
        self.tree.column("titulo", width=200)
        self.tree.column("descripcion", width=350)

        self.tree.pack(fill="both", expand=True, padx=10, pady=5)

    def load_tasks(self):
        for item in self.tree.get_children():
            self.tree.delete(item)

        tasks = self.service.get_all_tasks()

        for task in tasks:
            self.tree.insert("", "end", values=(task.id, task.titulo, task.descripcion))

    def on_create_click(self):
        try:
            titulo = self.entry_titulo.get()
            descripcion = self.entry_descripcion.get()
            self.service.create_task(titulo, descripcion)
            self.load_tasks()
            self.entry_titulo.delete(0, tk.END)
            self.entry_descripcion.delete(0, tk.END)
            self.entry_titulo.focus()
        except ValueError as e:
            messagebox.showwarning("Advertencia", str(e))

# ================= MAIN =================
if __name__ == "__main__":
    repository = TaskRepository()
    service = TaskService(repository)
    app = AppWindow(service)
    app.mainloop()
