### Participantes do Grupo

| Nome                         | TIA      |
| ---------------------------- | -------- |
| Gabriel Vicentin Negro       | 32137095 |
| Guilherme Oliveira Pereira   | 32165366 |
| Luiz Gabriel Profirio Mendes | 42082293 |

---

## Código
<pre>
    <code>
        public double calcularFatura(double mtInValorMedicao) {
             
        /* Declaracao de variaveis */
        double valorTarifaBase = 0.80;
        double multiplicadorTarifa;
        double descontoConsumo = 0.00;
        double mtOutValorFatura;
        
        
        // Coleta mes da medicao         
        LocalDate dataHoje = LocalDate.now();
        int mesMedicao = dataHoje.getMonthValue(); 
        
        
        /*  Verifica Mes de calculo para definir a bandeira e multiplicador
            da tarifa */
        if (mesMedicao >= 4 && mesMedicao <= 6) {
            
            multiplicadorTarifa = 1.5;
        }
        else if (mesMedicao >= 7 && mesMedicao <= 9){
            multiplicadorTarifa = 2.0;
        }
        else {
            multiplicadorTarifa = 1.0;
        }
        
        
        /* Verifica se o consumo (MWh) merece desconto */
        if (mtInValorMedicao < 300) {
            descontoConsumo = 0.10;
        }
                
        /* Calcula fatura */
        mtOutValorFatura = (((valorTarifaBase * multiplicadorTarifa) * mtInValorMedicao) * (1 - descontoConsumo));
        
        /* Retorno do metodo */
        return mtOutValorFatura;
    }
    </code>
</pre>

---

## Fluxo de Controle

![Fluxo de Controle](https://github.com/oguip/eng-software/blob/main/readme-files/fluxo-controle.png?raw=true)

---

## Tabela de decisão
| Caminho                | CT   | mesMedicao | mtInValorMedicao | mtOutValorFatura |
| ---------------------- | ---- | ---------- | ---------------- | ---------------- |
| A, B, C, G, H, I, J    | CT01 | 4          | 200              | 216              |
| A, B, C, G, I, J       | CT02 | 5          | 300              | 360              |
| A, B, D, E, G, H, I, J | CT03 | 7          | 200              | 288              |
| A, B, D, E, G, I, J    | CT04 | 8          | 300              | 480              |
| A, B, D, F, G, H, I, J | CT05 | 10         | 200              | 144              |
| A, B, D, F, G, I, J    | CT06 | 11         | 300              | 240              |

---
