
![MailProcessingFlow](https://github.com/user-attachments/assets/3e4b63ee-cddc-486f-8e28-d23e9c312b8f)


Graphviz

```

digraph MailProcessingFlow {
    rankdir=TB;
    bgcolor=transparent;
    node [shape=box, style=filled, fillcolor=lightgray, fontname="Helvetica"];

    O365Source [label="Office365 Mail"];
    IMAPSource [label="IMAP Mail"];
    MailAdapter [label="MailAdapter\n(Office365 / IMAP wrapper)"];
    ParsedMessage [label="GenericMailMessage\n(Typed Data Model)"];
    AttachmentExtractor [label="Attachment Extractor"];
    TempFolder [label="Temp Folder\n(Local Path)"];
    StatusBuilder [label="StatusBuilder / ResultBuilder"];
    UiPathProcess [label="UiPath Process\nConsumes Structured Data"];

    O365Source -> MailAdapter;
    IMAPSource -> MailAdapter;
    MailAdapter -> ParsedMessage;
    ParsedMessage -> AttachmentExtractor [label="if has attachments"];
    AttachmentExtractor -> TempFolder;
    ParsedMessage -> StatusBuilder;
    StatusBuilder -> UiPathProcess;
}
```