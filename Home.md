Command
dotnet --version

dotnet new webapi
dotnet dev-certs https --trust
dotnet ef dbcontext scaffold "Server=(local),1111;database=cmpos;user id=sa;password=Tel123456789!;" Microsoft.EntityFrameworkCore.SqlServer -o Models -c DatabaseContext --context-dir Database