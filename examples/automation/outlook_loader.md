# Автоматизация загрузки данных из Outlook

Типовой подход к автоматизации выгрузки вложений из почтовых писем и загрузки их в базу данных.

## Что реализовано в работе
- Ежедневное чтение вложений из почты (мем-ордера).
- Загрузка и обработка данных.
- Занесение данных в базу.
- Резервное копирование CSV.
- Анализ поступившей информации.

## Стек
`Outlook COM (pywin32)`, `pandas`, `SQLAlchemy`

## Пример чтения вложений (упрощённый)

```python
import pythoncom
import win32com.client

def save_attachments(outlook_folder, dest_dir):
    pythoncom.CoInitialize()
    outlook = win32com.client.Dispatch("Outlook.Application").GetNamespace("MAPI")
    folder = outlook.Folders.Item("MAILBOX").Folders.Item("INBOX")
    for msg in folder.Items:
        for att in msg.Attachments:
            att.SaveAsFile(f"{dest_dir}/{att.FileName}")
```

> Реальные имена папок и пути не публикуются — пример демонстрационный.