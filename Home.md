Welcome to the EstudosEntityframeworkcore wiki!

# Habilitar log no console
   optionsBuilder
                .UseSqlServer(strConnection)
**
                .EnableSensitiveDataLogging() // exibir conteudo dos parâmetros
                .LogTo(Console.WriteLine, LogLevel.Information); //Onde o log será exibido e o tipo de log.
**
        }