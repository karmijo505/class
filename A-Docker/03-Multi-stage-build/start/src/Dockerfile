FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build

WORKDIR /SRC

COPY MultiStage.csproj .

RUN dotnet restore MultiStage.csproj

COPY . .

RUN dotnet build MultiStage.csproj -c Release
RUN dotnet publish MultiStage.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0-alpine

WORKDIR /app

COPY --from=build /app .

ENV ASPNETCORE_URLS=http://+:5000
EXPOSE 5000

CMD ["dotnet", "MultiStage.dll"]

