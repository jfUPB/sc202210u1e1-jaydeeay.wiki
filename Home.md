# Código en alto nivel
            int Inicial = 16384;
            int F = 70;
            int C = 67;
            int Actual = Inicial;

            while (true)
            {
                if (M[24576] == C)
                {
                    while (Actual < 24576)
                    {
                        M[Actual] = -1;
                        Actual++;
                    }

                }


                if (M[24576] == F)
                {
                    while (Actual < 24576)
                    {
                        M[Actual] = 0;
                        Actual++;
                    }
                }

            }

# Instrucción de alto a bajo nivel

![](https://github.com/jfUPB/sc202210u1e1-jaydeeay/blob/master/1.png)
![](https://github.com/jfUPB/sc202210u1e1-jaydeeay/blob/master/2.png)