       
# Eksempler på hvordan bruke søk - forutsetter Arkivsøkmodell


```C#

       void Søk_etter_sakstittel ()
        {
            //søk etter sakstittel
            var søk = new ArkivsøkModell();

            søk.Parametre.Add(new Søkeparameter
            {
                Felt = "sakstittel",
                Operator = OperatorType.equal,
                StringVerdi  = new List<string>(){"Test"}
            }) ;

        }

        void Søk_etter_sakstitler()
        {
            //søk etter sakstittel
            var søk = new ArkivsøkModell();

            søk.Parametre.Add(new Søkeparameter
            {
                Felt = "sakstittel",
                Operator = OperatorType.inlist,
                StringVerdi = new List<string>() { "Test", "Best" }
            });

        }


        void Søk_etter_journaldato()
        {
            
            var søk = new ArkivsøkModell();
            var parameter = new Søkeparameter
            {
                Felt = "journaldato",
                Operator = OperatorType.greaterthan,
                DatoVerdi = new List<DateTime>()
                {
                    new DateTime(2010, 10, 1)
                }
            };

            søk.Parametre.Add(parameter);

        }

        void Søk_i_datointervall()
        {
            //søk i datointervall
            var søk = new ArkivsøkModell();
            var parameter = new Søkeparameter
            {
                Felt = "journaldato",
                Operator = OperatorType.between,
                DatoVerdi = new List<DateTime>()
                {
                    new DateTime(2010, 10, 1),
                    new DateTime(2010, 10, 2)
                }
            };

            søk.Parametre.Add(parameter);

        }
Pseudo sql
Select where sakstittel = 'Test'
Select where sakstittel in ('Test',"Best')
Select where journaldato >"2020-10-1"
Select where (journaldato >= '2020-10-1' and journaldato < '2020-20-2')
```


Eksempel på hvordan søk kan se ut med alle parametre:

```C#
        async void kombinertsøk()
        {
            //søk etter sakstittel
            var søk = new ArkivsøkModell();
            søk.Skip = 0;
            søk.Take = 100;
            søk.Parametre.Add(new Søkeparameter
            new Søkeparameter
            {
                Felt = "journaldato",
                Operator = OperatorType.between,
                DatoVerdi = new List<DateTime>()
                {
                    new DateTime(2010, 10, 1),
                    new DateTime(2010, 10, 2)
                }
            });


            søk.Parametre.Add(new Søkeparameter
            {
                Felt = "sakstittel",
                Operator = OperatorType.equal,
                StringVerdi  = new List<string>(){"Test"}
            }) ;

            var ret = await søk.UtførSøk();
        }
Pseudo sql 
Select where (journaldato >= '2020-10-1' and journaldato < '2020-20-2') and(sakstittel = 'Test')
```
