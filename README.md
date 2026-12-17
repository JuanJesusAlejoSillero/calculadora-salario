# 💰 Calculadora de Salario + Cotizaciones

- [💰 Calculadora de Salario + Cotizaciones](#-calculadora-de-salario--cotizaciones)
  - [📷 Apariencia](#-apariencia)
  - [⚠️ Descargo de responsabilidad](#️-descargo-de-responsabilidad)
  - [🚀 Uso](#-uso)
  - [🧮 Características](#-características)
  - [⚙️ Modelo de cálculo](#️-modelo-de-cálculo)
  - [🤝 Cómo contribuir](#-cómo-contribuir)
  - [📄 Licencia](#-licencia)

Calculadora web para estimar el salario bruto, el salario neto anual y por paga y el coste empresa aproximado en España, con modo individual y comparativo entre varios escenarios.

La aplicación **funciona completamente offline y es 100% privada**: todos los cálculos se realizan en el lado del cliente, es decir, en tu navegador, sin enviar ni recibir datos de servidores externos. Además, el navegador recuerda localmente tu último modo de uso y tus últimos escenarios mediante `localStorage`, sin salir de tu equipo.

## 📷 Apariencia

<details>
  <summary><strong>Vista previa de la calculadora - Click en ella para verla al completo</strong></summary>
  <a href="img/screenshot-fullpage.png" target="_blank">
    <p align="center">
      <img src="img/screenshot.png" alt="Vista previa de la calculadora">
    </p>
  </a>
</details>

## ⚠️ Descargo de responsabilidad

Los resultados proporcionados por la herramienta son **meramente orientativos** y **no constituyen asesoramiento fiscal**. Esta herramienta no sustituye a un gestor o asesor fiscal profesional. Las normativas pueden cambiar y cada caso personal (ingresos del cónyuge, discapacidad, deducciones autonómicas específicas, etc.) puede alterar significativamente el resultado real.

**Consulta siempre con un profesional antes de tomar decisiones económicas.**

## 🚀 Uso

1. Descarga el archivo [calculadora_salario.html](calculadora_salario.html) y ábrelo en tu navegador, o visita la versión alojada en mi servidor:

   [https://sh.juanje.net/salario](https://sh.juanje.net/salario)

2. Elige el modo de entrada con el selector superior: `bruto anual` o `neto por paga`.
3. Ajusta el salario bruto anual o el neto objetivo por paga.
4. Selecciona el territorio, el tipo de contrato, el grupo y la modalidad de cotización, la prima AT/EP aplicable, el número de hijos, si aplica familia numerosa, la edad y la situación de discapacidad.
5. Si seleccionas `5 o más hijos`, introduce además el número exacto para no perder el mínimo por descendientes adicional.
6. Elige el número de pagas al año.
7. Deja `Retención en nómina` en `Calculada` para usar la estimación automática, o cambia a `Personalizada` (se inicializa con el tipo calculado) e introduce el porcentaje si quieres simular una retención distinta.

La calculadora recuerda automáticamente en el mismo navegador el tema, el modo `bruto anual` o `neto por paga`, el modo `Calcular` o `Comparar salarios`, el número de escenarios visibles y los últimos importes, perfiles fiscales/laborales y ajustes de retención introducidos en cada escenario.

En 12 pagas, el modo inverso interpreta la entrada como **neto mensual**. Si eliges 13, 14, 15 o 16 pagas, la entrada se interpreta como **neto por paga** para mantener la coherencia del cálculo anual.

Si lo deseas, puedes activar el modo **Comparar salarios** para ver entre 2 y 10 situaciones diferentes lado a lado y ajustar el número de escenarios con los botones `+` y `−`.

## 🧮 Características

- Salario bruto anual ajustable entre 0 € y 300.000 € en el deslizador, ampliable automáticamente hasta 1.500.000 € al introducir importes superiores.
- Cálculo inverso del bruto anual a partir del neto mensual o del neto por paga.
- Cálculo en 12, 13, 14, 15 o 16 pagas.
- Escala diferenciada según territorio, incluyendo territorios forales y la deducción específica de Ceuta y Melilla.
- Cotización del trabajador desglosada en contingencias comunes, desempleo, formación profesional, MEI y cuota de solidaridad, con tope máximo y selector de modalidad con opciones `Automática`, `Base mínima del grupo` y `Remuneración efectiva`.
- Coste empresa estimado, con desglose de cuotas empresariales de 2026 y AT/EP configurable manualmente según CNAE u ocupación.
- Mínimos por descendientes con soporte para `5 o más hijos` indicando el número exacto.
- Deducción explícita por familia numerosa general o especial, con incremento por hijos adicionales sobre el mínimo estándar de la categoría.
- Ajuste del mínimo personal por edad del contribuyente.
- Tratamiento de discapacidad del contribuyente con tramos `33% al 64%`, `33% al 64% con movilidad reducida o asistencia` y `65% o más`.
- Reducción por obtención de rendimientos del trabajo y gasto deducible adicional para trabajador activo con discapacidad.
- Deducción adicional en cuota para rentas bajas vinculada al SMI 2026.
- Retención en nómina configurable en modo calculada o personalizada para simular solicitudes voluntarias al pagador.
- Separación entre `IRPF final estimado` y `retención aplicada en nómina`, con ajuste estimado en la renta cuando no coinciden.
- Modo comparación para evaluar entre 2 y 10 escenarios simultáneos.
- Tema oscuro y claro y detección automática del modo preferido en la primera visita, con contraste revisado y foco de teclado visible en ambos temas.
- Persistencia local automática del último estado de uso: modo salarial, modo simple o comparativo, número de escenarios y valores introducidos en cada calculadora.
- Funcionamiento completamente offline, sin necesidad de conexión a Internet.

## ⚙️ Modelo de cálculo

La calculadora aplica un modelo aproximado:

- Seguridad Social del trabajador según el Régimen General 2026: 4,70% por contingencias comunes, desempleo del 1,55% o 1,60% según el contrato, 0,10% por formación profesional, 0,15% por MEI y cuota de solidaridad cuando el salario supera la base máxima anual.
- Coste empresa aproximado según el Régimen General 2026: 23,60% por contingencias comunes, desempleo del 5,50% o 6,70% según el contrato, 0,20% de FOGASA, 0,60% por formación profesional, 0,75% por MEI, cuota de solidaridad empresarial cuando se supera la base máxima anual y la prima AT/EP que introduzca el usuario.
- Base de cotización calculada con base máxima mensual de 5.101,20 € y conmutación entre `Automática`, `Base mínima del grupo` o `Remuneración efectiva` según la modalidad elegida.
- En modo `Automática`, si el salario anual no es compatible con una base mínima anual de jornada completa, la calculadora aproxima el caso como jornada parcial o periodo inferior al año y cotiza sobre la remuneración declarada, siguiendo la distinción entre reglas generales y tiempo parcial de la Orden PJC/297/2026.
- La prima por accidentes de trabajo y enfermedades profesionales depende de la actividad y de la tarifa de primas aplicable al CNAE u ocupación, por lo que se configura manualmente; si no se informa, el coste empresa queda sin esa parte.
- Rendimiento neto del trabajo: bruto anual menos Seguridad Social y 2.000 € de gastos deducibles generales, más el gasto adicional por trabajador activo con discapacidad cuando procede.
- Reducción por obtención de rendimientos del trabajo según el artículo 20 de la LIRPF para salarios bajos.
- El mínimo personal y familiar no se resta de la base sin más: se calcula la cuota completa y se descuenta el efecto del mínimo en cuota, como hace la LIRPF.
- Cuota IRPF calculada como suma de la escala estatal y la escala autonómica o foral seleccionada, incluyendo el tratamiento específico de Ceuta y Melilla.
- La `retención en nómina` puede seguir una estimación calculada a partir de la carga fiscal anual o fijarse manualmente como porcentaje del bruto para simular una retención inferior o superior; esto afecta al neto anual cobrado, al neto por paga y a la regularización estimada en la renta, pero no cambia el `IRPF final estimado`. El neto anual mostrado resta del bruto la Seguridad Social y la retención aplicada; el IRPF final se muestra como referencia para estimar la liquidación en la renta.
- Deducción adicional en cuota para rentas bajas en 2026: 590,89 € hasta 17.094 € y reducción lineal hasta 20.048,45 €.
- Deducción por familia numerosa general o especial con 600 € extra por cada hijo que exceda el umbral estándar de la categoría; el límite por cotizaciones se aproxima con la cuota obrera calculada y no se modelan abono anticipado, cesiones ni devoluciones por encima de cuota.
- Cuando partes de un neto por paga, el bruto anual se estima con una búsqueda binaria sobre la misma función de `Seguridad Social + retención aplicada en nómina` que utiliza la vista de resultados, evitando desajustes entre el modo inverso y el neto por paga mostrado.

El resultado mostrado es una estimación orientativa del neto anual, del neto por paga y de los porcentajes efectivos de cotización e IRPF.

## 🤝 Cómo contribuir

Originalmente hice esta herramienta para uso privado pero creo que puede ser de utilidad a otros, por eso decidí publicarla.

Si detectas un problema o quieres proponer una mejora, te animo a abrir una [pull request](https://github.com/JuanJesusAlejoSillero/calculadora-salario/pulls) con los cambios que harías o una [issue](https://github.com/JuanJesusAlejoSillero/calculadora-salario/issues) describiendo el problema encontrado.

**¡Muchas gracias!**

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU Affero General Public License v3.0 (AGPL-3.0)**. Consulta el archivo [LICENSE](LICENSE) para el texto completo.
