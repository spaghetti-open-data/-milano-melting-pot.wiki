Rappresentiamo la segregazione urbana con l'entropia di Shannon, cioè

    H_res = - sum_i[p_i * (1/log(p_i)]

dove `p_i`rappresenta la proporzione di immigrati dell'etnia `i` in quel quartiere e in quell'anno.

`H_res` indica la segregazione per residenza. Costruiamo poi un indice analogo, `H_scu`, che indica la segregazione scolastica. A questo punto, l'espressione

    (H_res - H_scu) / H_scu

Indica il contributo della scuola all'integrazione. Se la popolazione scolastica è meno segregata della popolazione del quartiere in cui la scuola si trova, `H_res - H_scu > 0`; la scuola dà un contenuto positivo all'integrazione. Viceversa se `H_res - H_scu < 0`.

Michael J. White, 1983. “The Measurement of Spatial Segregation” American Journal of Sociology 88 (5):1008-1018