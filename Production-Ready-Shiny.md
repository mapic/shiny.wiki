# Shiny in a `prod` env

RStudio in Production workshop: https://kellobri.github.io/shiny-prod-book/course-intro.html#workshop-objectives


## Hva betyr produksjonsklar?
### 1. Tester
- [`shinytest`](https://resources.rstudio.com/rstudio-blog/shinytest-automated-testing-for-shiny-apps)
- sammenlikne snapshots (GUI)
- sammenlikne verdier (data/utregninger)

### 2. Ytelse
- profilering
- `profvis`
- optimalisere app

### 3. Package miljø
- packages (frozen)
- sørge for at miljøet er likt
- samme versjoner av alle pakker
- løses med Docker, eventuelt K8 i Azure
- hvis pakkeversjoner oppdateres, så må også dette testes (i container)


### 4. Brukervennlig design 
- css regler, etc.
- vi kan lage standardiserte maler for designuttrykk
- eksempel:
```css 
width: 50%;
text-align: left;
margin: 0 auto;
```
<img width="817" alt="Screen Shot 2019-09-09 at 20 07 56" src="https://user-images.githubusercontent.com/2197944/64555410-8c310780-d33d-11e9-8166-494772c2a939.png">

### 5. Monitorering
- logging av brukere


# Anbefalt CI/CD arbeidsflyt
- Fytte alt til Azure (devops, server VMs)
- Pushe R app kode med Git istedet for SFTP. 
- Når kode pushes, så kjører vi automatiske tester
- Generelt oppsett:
<img width="770" alt="Screen Shot 2019-09-09 at 19 59 20" src="https://user-images.githubusercontent.com/2197944/64554760-54759000-d33c-11e9-9d40-994bf70bd2b2.png">

- Når testene er OK, så kan vi legge koden over til `STAGING` og `PROD` servere
<img width="674" alt="Screen Shot 2019-09-09 at 20 00 21" src="https://user-images.githubusercontent.com/2197944/64554858-796a0300-d33c-11e9-8880-a3f98c0e20ac.png">



### Spørsmål å tenke igjennom
1. Hvor ofte vil appene oppdateres, og hvor omfattende vil endringene være?
2. Hvor ofte vil nye apper publiseres?
3. Hvor kompliserte er appene?
4. Hvor kommer dataen fra, og vil denne endres mye? 

### Referanser
- https://community.rstudio.com/t/creating-an-azure-pipelines-yml-for-azure-devops-testing-packages-shiny-scripts/32471
- [DevOps Workflow](https://docs.microsoft.com/en-us/dotnet/architecture/containerized-lifecycle/docker-devops-workflow/docker-application-outer-loop-devops-workflow)
- https://kellobri.github.io/shiny-prod-book/application-testing-shinytest.html
- https://github.com/rstudio/webinars/blob/master/48-shinytest/shinytest.pdf