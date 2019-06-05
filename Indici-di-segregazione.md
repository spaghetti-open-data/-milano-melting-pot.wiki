Rappresentiamo la segregazione urbana con l'entropia di Shannon, cioè

    H_res = - sum_i[p_i * (1/log(p_i)]

dove `p_i`rappresenta la proporzione di immigrati dell'etnia `i` in quel quartiere e in quell'anno.

Intuitivamente, l'entropia è una misura di quanta informazione aggiunge un evento casuale. Nel nostro contesto, questa è la stessa cosa della diversità del quartiere. Immaginiamo di camminare per la strada di un quartiere di Milano, e incontrare per caso una persona. Di che nazionalità è? In un quartiere completamente omogeneo, lo sappiamo già: questa persona è dell'unica nazionalità presente nel quartiere. L'incontro non aggiunge informazione. Dunque `H_res = 0`, e questo valore indica segregazione assoluta.

Se invece nel quartiere vivono persone di diverse nazionalità in proporzione identica, allora incontrare una persona è come lanciare un dado, con tante facce quante sono le nazionalità. Prima dell'incontro non possiamo dire, a priori, che sia più probabile incontrare un francese di un pakistano. Dunque, l'incontro stesso aggiunge il massimo di informazione: `H_res = 1`, e questo valore indica massima diversità.


`H_res` indica dunque la diversità del quartiere, riferita alla residenza. Costruiamo poi un indice analogo, `H_scu`, che indica la diversità scolastica. A questo punto, l'espressione

    (H_res - H_scu) / H_scu

Indica il contributo della scuola all'integrazione. Se la popolazione scolastica è meno segregata della popolazione del quartiere in cui la scuola si trova, `H_res - H_scu > 0`; la scuola dà un contenuto positivo all'integrazione. Viceversa se `H_res - H_scu < 0`.

Michael J. White, 1983. “The Measurement of Spatial Segregation” American Journal of Sociology 88 (5):1008-1018