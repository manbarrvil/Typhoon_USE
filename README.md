# Typhoon_USE

Repositorio de investigación y docencia (materiales de la SUNRISE Summer School) para simulación Hardware-in-the-Loop (HIL) y control de convertidores de potencia conectados a red: controladores de corriente/tensión/potencia en marco dq, VSG (generador síncrono virtual), STATCOM y DAB (dual active bridge). Todo está construido sobre el toolchain de Typhoon HIL.

La mayor parte del repositorio son proyectos de herramientas gráficas de fabricante (modelos de Typhoon Schematic Editor, paneles SCADA, proyectos de DSP en Code Composer Studio). El código Python editable está en `HIL_API/`, `Goose_Protocol/` y `TyphoonSim/ODE_plant.py`. No hay sistema de build, manifiesto de dependencias ni suite de tests a nivel raíz.

## Índice

1. [Mapa rápido](#mapa-rápido)
2. [Tipos de archivo](#tipos-de-archivo)
3. [Convenciones de nombres](#convenciones-de-nombres)
4. [Archivos en la raíz](#archivos-en-la-raíz)
5. [HIL_API/](#hil_api)
6. [Real_time_sim_VHIL/](#real_time_sim_vhil)
7. [TyphoonSim/](#typhoonsim)
8. [SS_Belgrade_25/](#ss_belgrade_25)
9. [Material_to_Typhoon/](#material_to_typhoon)
10. [chil_CCS/](#chil_ccs)
11. [chil_Auto_code_gen/](#chil_auto_code_gen)
12. [Andrei_unb_vsg/](#andrei_unb_vsg)
13. [Goose_Protocol/](#goose_protocol)
14. [docs/](#docs)
15. [Estructura de un proyecto CCS auto-generado](#estructura-de-un-proyecto-ccs-auto-generado)
16. [Requisitos y primeros pasos](#requisitos-y-primeros-pasos)

## Mapa rápido

| Carpeta | Para qué sirve | Modo de ejecución |
|---|---|---|
| [`HIL_API/`](HIL_API) | Scripts Python que compilan, ejecutan y capturan simulaciones Typhoon, con dashboard web | Python + VHIL |
| [`Real_time_sim_VHIL/`](Real_time_sim_VHIL) | Modelos de tiempo real/VHIL (incluido el que usa `HIL_API`) y modelos de pérdidas | HIL / VHIL |
| [`TyphoonSim/`](TyphoonSim) | Modelos offline de desarrollo y la ODE analítica de la planta LCL | Offline (TyphoonSim) |
| [`SS_Belgrade_25/`](SS_Belgrade_25) | Material de la Summer School de Belgrado 2025 | Offline, HIL y CHIL |
| [`Material_to_Typhoon/`](Material_to_Typhoon) | Paquete del material del curso preparado para entregar a Typhoon | Offline, HIL y CHIL |
| [`chil_CCS/`](chil_CCS) | Modelos CHIL con el controlador programado a mano en CCS | CHIL |
| [`chil_Auto_code_gen/`](chil_Auto_code_gen) | Modelos CHIL con generación automática de código para el DSP | CHIL |
| [`Andrei_unb_vsg/`](Andrei_unb_vsg) | VSG para redes desequilibradas (PI-VSG) y comparativas con Simulink | Offline, HIL y CHIL |
| [`Goose_Protocol/`](Goose_Protocol) | Publicador/suscriptor GOOSE (IEC 61850) en Python con Scapy | Python + red |
| [`docs/`](docs) | Presentaciones y PDFs del curso | — |

## Tipos de archivo

| Extensión / patrón | Qué es | ¿Se edita a mano? |
|---|---|---|
| `.tse` | Proyecto de Typhoon Schematic Editor. Es la fuente de verdad de cada modelo. | No: abrir en Schematic Editor |
| `"<modelo> Target files/"` | Salida de compilación del `.tse` (`.cpd`, `TyphoonSim.exe`, DLLs, `model_info.xml`, `.json`, `comm_desc.txt`, etc.). | No: recompilar |
| `.cpd` | Modelo compilado. Es lo que carga `hil.load_model()`; nunca se le pasa el `.tse`. | No |
| `.cus` / `.runx.cus` | Panel HIL SCADA (botones, gráficas, entradas del usuario). | No: abrir en HIL SCADA |
| `.runx` | Configuración de ejecución de Typhoon HIL Control Center (qué modelo, qué panel, ajustes). | No |
| `.slx` | Modelo de Simulink. | No: abrir en MATLAB |
| `.m` | Script de MATLAB. | Sí |
| `.icd` / `.scd` | Ficheros SCL de IEC 61850 (configuración de IED / subestación). | Con cuidado |
| `.xml` de semiconductores | Curvas de pérdidas de IGBT/diodo para los modelos térmicos de Typhoon. | No |
| Carpetas `*_acg/`, `ti_dab/`, `harm_ctrl_acg/`... | Proyectos de Code Composer Studio con código C generado desde Typhoon. | Solo el andamiaje (ver [abajo](#estructura-de-un-proyecto-ccs-auto-generado)) |
| `.ccsproject`, `.cproject`, `.project`, `.settings/`, `.launches/` | Metadatos del proyecto CCS/Eclipse. | No: los gestiona CCS |
| `.ccxml` | Configuración del target de depuración (TMS320F28379D + sonda). | No: los gestiona CCS |
| `.zip` / `.rar` | Copias comprimidas de proyectos o carpetas. | — |

## Convenciones de nombres

Los nombres de los modelos se componen de piezas que se repiten en todo el repositorio:

| Pieza | Significado |
|---|---|
| `dq_` / `albe_` | Control en marco síncrono dq / en marco estacionario αβ |
| `current_ctrl` | Lazo de control de corriente |
| `power_ctrl` | Lazo externo de potencia P/Q sobre el lazo de corriente |
| `pivsg_ctrl` / `pi_vsg` | Generador síncrono virtual basado en PI |
| `unb_pi_vsg` | PI-VSG para condiciones de red desequilibrada |
| `statcom_ctrl` | Funcionamiento como STATCOM (soporte de reactiva/tensión) |
| `statcom_react_ctrl` / `_react_harm_ctrl` | STATCOM con control de reactiva / con compensación de armónicos |
| `pi_cc` / `ip_cc` | Control de corriente con estructura PI / IP |
| `pi_vc` | Control de tensión con PI |
| `upi_cc` | Control de corriente con PI universal (secuencias positiva/negativa) |
| `pi_ol` | PI en lazo abierto |
| `_avm` | Modelo de valor medio (average value model) del convertidor, sin conmutación |
| `_ODE` | Modelo usado para contrastar con la ODE analítica de `ODE_plant.py` |
| `vsc_3ph3w` / `3ph4w` | Convertidor trifásico de 3 hilos / 4 hilos |
| `b2b` | Convertidor back-to-back |
| `_sim` | Modelo para simulación (offline o en tiempo real dentro del propio modelo) |
| `_vhil` | Variante preparada para Virtual HIL |
| `_rt` | Variante para tiempo real |
| `_sec` | Variante con separador de secuencias positiva/negativa |
| `_v1`, `_v2`, `_v3` | Versión. En el material del curso, `v2` = offline/CHIL y `v3` = tiempo real |
| `_SCADA` | Panel SCADA asociado al modelo del mismo nombre |
| `placa_roja` / `placa_verde` | Variantes para las dos placas DSP del laboratorio (roja / verde) |

## Archivos en la raíz

| Archivo | Qué es |
|---|---|
| [`README.md`](README.md) | Este documento. |
| [`CLAUDE.md`](CLAUDE.md) | Instrucciones para Claude Code sobre cómo trabajar en el repositorio. |
| [`.gitignore`](.gitignore) | Ignora `__pycache__/` y `*.pyc`. |
| [`pss_design.ipynb`](pss_design.ipynb) | Notebook (en español, preparado para Google Colab) de modelado de máquinas síncronas y diseño de estabilizadores de potencia (PSS). Usa `pydae`/`pydae-bps`/`casadi` sobre el sistema `k13p2`: construye el modelo, calcula el estado estacionario y el análisis de pequeña señal, diseña el PSS con las constantes K de Heffron-Phillips y con el método de los residuos, y añade un POD (power oscillation damper) con 2 washouts y 3 lead-lag. |
| [`UPI_CC_3ph_4w_seq_23b.slx`](UPI_CC_3ph_4w_seq_23b.slx) | Modelo de Simulink (R2023b) de control de corriente UPI para un convertidor trifásico de 4 hilos con descomposición en secuencias. |
| [`chil_CCS.zip`](chil_CCS.zip) | Copia comprimida de la carpeta `chil_CCS/`. |

## HIL_API/

Automatización en Python de simulaciones Typhoon HIL/VHIL de punta a punta: compilar el modelo → cargarlo → ejecutar → aplicar eventos → capturar señales → guardar CSV → generar figuras. El caso de estudio es un barrido paramétrico de la constante de tiempo `tau_c` del controlador de corriente dq. Para la referencia completa de `typhoon.api.hil`, ver [`HIL_API/CLAUDE.md`](HIL_API/CLAUDE.md).

| Archivo | Qué hace |
|---|---|
| [`main.py`](HIL_API/main.py) | Punto de entrada principal. Por defecto ejecuta `run_interactive()`: abre el dashboard web, espera a que el usuario elija `tau_c` (ejecución única o barrido) y lanza las simulaciones. `run_batch()` hace el barrido sobre `TAU_C_VALUES` sin dashboard. Define el `.tse` a usar (`Real_time_sim_VHIL/dq_current_ctrl_v3_vhil.tse`), la ruta de Typhoon HIL Control Center, las señales a capturar y la secuencia de eventos (cierre del contactor `Plant.S1` en t = 1 s, `startAC` en 1,1 s, escalón de `i_d_ref` en 1,5 s y de `i_q_ref` en 2,0 s). |
| [`hil_simulation.py`](HIL_API/hil_simulation.py) | Funciones reutilizables sobre la API de Typhoon: `compile_if_needed()` (compila `.tse` → `.cpd` solo si el `.tse` es más reciente), `launch_control_center()` / `kill_control_center()`, `load_model()`, `set_scada_input()`, `start_simulation_and_capture()` (captura forzada a 50 µs), `schedule_contactor_close()`, `run_loop()` (bucle temporal que dispara los eventos y envía muestras al dashboard), `stop_simulation()` (detiene y vuelca el buffer de captura a CSV). |
| [`dashboard.py`](HIL_API/dashboard.py) | Servidor Flask con dashboard en vivo (`http://127.0.0.1:5000`). Muestra `id`, `iq` y sus referencias en tiempo real mediante Server-Sent Events y permite lanzar una ejecución única o un barrido de `tau_c`. Expone `push_signals()`, `set_status()`, `wait_for_run_request()`, etc. para que el hilo de simulación se comunique con él. |
| [`plotting.py`](HIL_API/plotting.py) | Figuras con matplotlib: `plot_dq_currents()` (una ejecución), `plot_dq_currents_comparison()` (varias `tau_c` superpuestas), `plot_dq_currents_zoom()` (ventana alrededor de un escalón). Guarda en SVG y PDF. También crea las carpetas de resultados y construye las rutas de cada ejecución. |
| [`plot_only.py`](HIL_API/plot_only.py) | Regenera las figuras de comparación y zoom a partir de los CSV existentes, sin volver a simular. |
| [`first_model_python.py`](HIL_API/first_model_python.py) | Primer script de ejemplo, autónomo: abre Control Center, carga el `.cpd` en VHIL, captura `id/iq`, aplica los escalones y dibuja el resultado. Útil para entender la API paso a paso. |
| [`CLAUDE.md`](HIL_API/CLAUDE.md) | Comando de ejecución, dependencias y chuleta de la API `typhoon.api.hil`. |
| [`docs/report.md`](HIL_API/docs/report.md) / [`report.pdf`](HIL_API/docs/report.pdf) | Informe (inglés) del framework y del barrido paramétrico de `tau_c` (1, 5 y 10 ms). El PDF se genera con Pandoc a partir del `.md`. |
| `results/*.csv` | Señales capturadas (`SCADA.is_d_ref`, `is_q_ref`, `id`, `iq`). Un fichero por `tau_c` (`step_id_ref_iq_ref_tau_c_<valor>.csv`). Salida generada. |
| `results/fig/svg/`, `results/fig/pdf/` | Figuras generadas: respuesta individual, comparación y zooms en 1,5 s y 2,0 s. |

## Real_time_sim_VHIL/

Modelos de tiempo real con el controlador implementado dentro del propio modelo Typhoon. Se ejecutan en un HIL físico o en Virtual HIL.

| Archivo | Qué es |
|---|---|
| `dq_current_ctrl_v3_vhil.tse` | Control de corriente dq preparado para VHIL. **Es el modelo que usan los scripts de `HIL_API/`.** |
| `dq_current_ctrl_v3_sim.tse` | Control de corriente dq para tiempo real (HIL). |
| `dq_power_ctrl_v3_sim.tse` | Control de potencia P/Q. |
| `dq_pivsg_ctrl_v3_sim.tse` | PI-VSG. |
| `dq_statcom_ctrl_v3_sim.tse` | STATCOM. |
| `dq_*_ctrl_v3_SCADA.cus` + `.runx` | Panel SCADA y configuración de ejecución de cada uno de los cuatro modelos anteriores. |
| `dq_unb_pi_vsg_ctrl_rt_v1.tse`, `_rt_v2.tse` | PI-VSG para red desequilibrada, versiones de tiempo real. Sus `Target files` están en `TyphoonSim/`. |
| `dq_un_pi_vsg_SCADA_rts.cus` | Panel SCADA de los modelos `dq_unb_pi_vsg_ctrl_rt_*`. |
| `dq_current_ctrl_losses_sim.tse` | Control de corriente con cálculo de pérdidas en los semiconductores. |
| `dq_current_ctrl_losses_IGBT_sim.tse` | Igual, con modelo de pérdidas de IGBT basado en datasheet. |
| `5SNG 0150Q170300_IGBT.xml` / `_Diode.xml` | Curvas de pérdidas del módulo IGBT ABB 5SNG 0150Q170300 (IGBT y diodo). |
| `SKiiP 24AC12T7V1 IGBT.xml` / `Diode.xml` | Curvas de pérdidas del módulo Semikron SKiiP 24AC12T7V1. |
| `Model with XML files/Model with XML files/` | Ejemplo de Typhoon de cálculo de pérdidas y modelo térmico de un accionamiento de máquina de inducción (`indm loss calc.tse`, su panel `.cus`, el diagrama `.svg`, los XML del módulo ABB y las imágenes de los bloques de electrónica de potencia). Sirve de referencia para los modelos `_losses`. |
| `Imagen/` y `Imagen.zip` | Imágenes que usan los paneles SCADA (logos, esquemas de los controladores). No cambiar rutas relativas. |

## TyphoonSim/

Modelos offline (solo software, compilados a `TyphoonSim.exe`). Es la carpeta de desarrollo donde se prueban las variantes antes de pasarlas al curso o a tiempo real.

**Script y datos de la planta**

| Archivo | Qué es |
|---|---|
| [`ODE_plant.py`](TyphoonSim/ODE_plant.py) | Deriva con SymPy la ODE en espacio de estados de la planta con filtro LCL en marco dq (estados `it_d, it_q, vc_d, vc_q, is_d, is_q`; entradas `vt_d, vt_q, vs_d, vs_q`). Imprime las matrices A y B y el punto de equilibrio, simbólicos y numéricos, y los guarda en los JSON siguientes. |
| `ODE_AB_matrices.json` | Matrices A y B simbólicas. |
| `ODE_equations.json` | Ecuaciones diferenciales de cada estado. |
| `ODE_equilibrium.json` | Punto de equilibrio simbólico. |
| `ODE_AB_equilibrium_numeric.json` | A, B y equilibrio con parámetros numéricos. |
| `ODE_equilibrium_value.json` | Punto de equilibrio totalmente numérico. |

**Modelos `.tse`**

| Modelo | Qué contiene |
|---|---|
| `RLC_example.tse` | Ejemplo básico de circuito RLC para aprender Schematic Editor. |
| `open_loop_ctrl.tse`, `open_loop_ctrl_v1.tse` | Convertidor en lazo abierto (modulación sin control). |
| `dq_current_ctrl_v1/v2/v3_sim.tse` | Evolución del control de corriente dq. |
| `dq_current_ctrl_ODE_sim.tse`, `_v1`, `_v2` | Control de corriente con la planta implementada a partir de la ODE, para validar el esquemático frente a `ODE_plant.py`. |
| `dq_pi_cc.tse`, `dq_pi_cc_sim.tse` | Control de corriente con estructura PI. |
| `dq_pi_cc_avm.tse` | Control de corriente PI con modelo de valor medio del convertidor. |
| `dq_ip_cc.tse`, `dq_ip_cc_avm.tse` | Control de corriente con estructura IP (conmutado y valor medio). |
| `dq_pi_vc_sim.tse` | Control de tensión PI. |
| `albe_current_ctrl_v1_sim.tse` | Control de corriente en marco αβ. |
| `dq_power_ctrl_v1/v2_sim.tse` | Control de potencia P/Q. |
| `dq_statcom_ctrl_v1/v2_sim.tse` | STATCOM. |
| `dq_statcom_react_ctrl_v1/v2_sim.tse` | STATCOM con control de reactiva. |
| `dq_statcom_react_harm_ctrl_v1_sim.tse` | STATCOM con control de reactiva y de armónicos. |
| `dq_pi_vsg_ctrl_v1.tse`, `dq_pivsg_ctrl_v2_sim.tse` | PI-VSG. |
| `dq_unb_pi_vsg_ctrl_v1.tse` | PI-VSG para red desequilibrada. |
| `E_PI_VSG_v3.tse`, `E_IP_VSG.tse` | VSG mejorado (*enhanced*, de ahí la `E`) con estructura PI e IP (trabajo más reciente). |
| `b2b_sim.tse` | Convertidor back-to-back. |

Las carpetas `"<modelo> Target files/"` contienen la compilación de cada modelo. Algunas (`dq_current_ctrl_v2_sim_avm`, `dq_unb_pi_vsg_ctrl_rt_v1/v2`) no tienen `.tse` en esta carpeta: son restos de modelos movidos o renombrados.

## SS_Belgrade_25/

Material de la SUNRISE Summer School de Belgrado 2025: los mismos cuatro controladores (`dq_current_ctrl`, `dq_power_ctrl`, `dq_pivsg_ctrl`, `dq_statcom_ctrl`) en tres modos de ejecución.

| Subcarpeta / archivo | Qué es |
|---|---|
| `Off_sim/dq_*_ctrl_v2_sim.tse` | Simulación offline (sin HIL) de los cuatro controladores. |
| `RT_sim/dq_*_ctrl_v3_sim.tse` | Simulación en tiempo real con el controlador dentro del modelo. |
| `RT_sim/dq_*_ctrl_v3_SCADA.cus` + `.runx` | Panel SCADA y configuración de ejecución de cada modelo de tiempo real. |
| `RT_sim/Imagen/` | Imágenes de los paneles SCADA. |
| `RT_sim/auxiliar/dq_current_ctrl_vopt_sim.tse`, `ejemplo.cus` | Modelo y panel adicionales de ejemplo. |
| `RT_sim/allure-html/` | Informe Allure estático de una ejecución de tests automáticos (TyphoonTest/pytest `test_ganancias.py::test_potencia`). Abrir `index.html` en el navegador. El código del test no está en el repo. |
| `chil/dq_*_ctrl_v2.tse` | Modelos CHIL: la planta corre en el HIL y el controlador en el DSP. |
| `chil/dq_*_ctrl_SCADA.runx.cus` | Paneles SCADA de los modelos CHIL. |
| `chil/settings_v2.runx`, `settings_statcom_v2.runx` | Configuraciones de ejecución (general y STATCOM). |
| `chil/dq_current_ctrl_acg/` | Proyecto CCS (TMS320F28379D) con el control de corriente generado automáticamente desde `dq_current_ctrl_v2.tse`. Ver [estructura](#estructura-de-un-proyecto-ccs-auto-generado). |
| `chil/CCS/` | Versión anterior para el DSP F28335: `vsc_3ph3w_v1.tse`, `vsc_3ph3w_STATCOM_v1.tse`, su panel, `settings_v1.runx` y los proyectos CCS comprimidos `DSP_SUNRISE_SS_F28335.zip` / `DSP_SUNRISE_SSS_F28335.zip`. |
| `F28335/` | Montaje CHIL con la placa F28335: `Schematic_F28335.tse`, paneles `SCADA_F28335.cus` (inglés) y `SCADA_F28335_esp.cus` (español), `settings.runx` y el proyecto CCS `DSP_SUNRISE_SS_F28335.rar`. |
| `students/Off_sim/` | Versión para estudiantes de las simulaciones offline (corriente, potencia y STATCOM). |

## Material_to_Typhoon/

Paquete del material del curso preparado para entregar a Typhoon. Tiene su propio [`README.txt`](Material_to_Typhoon/README.txt) (inglés) y [`CLAUDE.md`](Material_to_Typhoon/CLAUDE.md).

- `Off_sim/`, `RT_sim/` y `chil/chil_CCS/` son copias de `SS_Belgrade_25/Off_sim`, `RT_sim` y `chil` (sin `F28335/` ni `students/`). Nada las mantiene sincronizadas: un cambio en una carpeta hay que copiarlo a mano a la otra.
- `chil/chil_Automatic_Code_Generation/` solo existe aquí: los cuatro modelos `dq_*_ctrl_v2.tse`, sus paneles (`dq_STATCOM_ctrl_SCADA.runx.cus` con mayúsculas) y `settings_v2.runx` / `settings_statcom_v2.runx`, preparados para el flujo Typhoon → CCS 12.1 de generación automática de código. No incluye el proyecto generado. Las rutas `ccs_project_path` / `ccs_root_path` dentro de cada `.tse` son absolutas del PC del autor y hay que cambiarlas antes de generar código.
- `exercises/Exercises.docx`: enunciados de los ejercicios del curso.

## chil_CCS/

Modelos CHIL del convertidor trifásico de 3 hilos (`vsc_3ph3w`) en los que el controlador se programa a mano en Code Composer Studio (no se genera desde Typhoon).

| Archivo | Qué es |
|---|---|
| `vsc_3ph3w.tse` | Modelo base del convertidor para CHIL. |
| `vsc_3ph3w_v1.tse` | Versión 1 del modelo. |
| `vsc_3ph3w_v1_placa_roja.tse`, `_placa_roja_v1.tse` | Variantes para la placa DSP roja del laboratorio. |
| `vsc_3ph3w_v1_placa_verde.tse` | Variante para la placa DSP verde del laboratorio. |
| `vsc_3ph3w_STATCOM.tse`, `vsc_3ph3w_STATCOM_v1.tse` | Variantes en modo STATCOM. |
| `vsc_3ph3w_scada.runx.cus` | Panel SCADA. |
| `settings.runx`, `settings_v1.runx` | Configuraciones de ejecución. |

## chil_Auto_code_gen/

Modelos CHIL en los que Typhoon genera automáticamente el código C del controlador para el DSP TI F28379D.

### `VSC_USE/`

Según su [`readme.txt`](chil_Auto_code_gen/VSC_USE/readme.txt): `originals/` es el material de la primera summer school (controlador programado en CCS) y `updated/` es la versión adaptada a generación automática de código.

**`originals/`**: `vsc_3ph3w.tse`, `vsc_3ph3w_scada.runx.cus` y `settings_v1.runx`.

**`updated/`**

| Archivo / carpeta | Qué es |
|---|---|
| `vsc_3ph3w.tse`, `vsc_3ph3w_scada.runx.cus` | Modelo original adaptado a generación de código y su panel. |
| `dq_current_ctrl_v1.tse`, `_v2.tse` + `dq_current_ctrl_SCADA.runx.cus` | Control de corriente dq. |
| `dq_power_ctrl_v1.tse`, `_v2.tse` + `dq_power_ctrl_SCADA.runx.cus` | Control de potencia P/Q. |
| `dq_statcom_ctrl_v1.tse`, `_v2.tse` + `dq_STATCOM_ctrl_SCADA.runx.cus` | STATCOM. |
| `dq_statcom_react_ctrl_v1.tse` + `dq_STATCOM_react_ctrl_SCADA.runx.cus` | STATCOM con control de reactiva. |
| `dq_statcom_react_harm_ctrl_v1.tse` | STATCOM con reactiva y armónicos. |
| `dq_pivsg_ctrl_v2.tse` + `dq_pivsg_ctrl_SCADA.runx.cus` | PI-VSG. |
| `dq_unb_pi_vsg_ctrl_v1.tse` + `dq_unb_pi_vsg_ctrl_SCADA.cus` | PI-VSG para red desequilibrada. |
| `albe_current_ctrl_v1.tse`, `albe_bal_current_ctrl_v1.tse`, `albe_ubal_current_ctrl_v1.tse` + `albe_current_ctrl_SCADA.runx.cus` (y su `.bak`) | Control de corriente αβ: general, red equilibrada y red desequilibrada. |
| `ol_3ph4w_v1.tse` + `ol_3ph4w_SCADA.runx.cus` | Convertidor trifásico de 4 hilos en lazo abierto. |
| `pll_testing.tse` | Modelo para probar el PLL. |
| `settings_v1.runx`, `settings_v2.runx`, `settings_STATCOM.runx`, `settings_statcom_v2.runx` | Configuraciones de ejecución. |
| `dq_current_ctrl_acg/`, `dq_power_ctrl_acg/`, `dq_STATCOM_ctrl_acg/`, `dq_STATCOM_react_ctrl_acg/`, `dq_STATCOM_react_harm_ctrl/`, `dq_unb_pi_vsg_acg/`, `albe_current_ctrl_acg/`, `harm_ctrl_acg/`, `ole_3ph4w_v1_acg/` | Proyectos CCS generados desde el modelo del mismo nombre. En `dq_current_ctrl_acg/` y `dq_STATCOM_react_harm_ctrl/` faltan los `.c/.h` generados: se regeneran desde Typhoon. |
| `to_student_Calidad/` y `to_student_Calidad.zip` | Paquete para alumnos de la asignatura de Calidad: modelos `v1` de corriente, potencia y STATCOM (CHIL y `_sim`), sus paneles y `settings`. |

### `Caio_template/`

Plantilla de un DAB (dual active bridge) en tres etapas:

| Archivo | Qué es |
|---|---|
| `model1_DAB_MIL_TySim_IndivSwitches.tse` | Model-in-the-Loop en TyphoonSim con interruptores individuales. |
| `model2_DAB_MIL_TySim_and_RT_DCDC.tse` + `.cus` | MIL en TyphoonSim y en tiempo real con el bloque DC/DC de Typhoon. |
| `model3_DAB_CHIL_RCP_updated.tse` + `.cus` | CHIL/RCP con el controlador en el DSP. |
| `ti_dab/` | Proyecto CCS generado para el DAB. El subsistema generado se llama `ti_exp.c/.h`. |

## Andrei_unb_vsg/

Trabajo sobre el PI-VSG para red desequilibrada y comparativas de control de corriente con Simulink.

| Archivo | Qué es |
|---|---|
| `dq_unb_pi_vsg_ctrl_v3.tse` | PI-VSG para red desequilibrada, versión 3. Implementa el control del artículo [IEEE 11372210](https://ieeexplore.ieee.org/abstract/document/11372210). |
| `dq_unb_pi_vsg_ctrl_rt_v3.tse` | Idem, versión de tiempo real. |
| `dq_unb_pi_vsg_ctrl_sec.tse`, `_sec_v1.tse`, `_sec_rt.tse` | Variantes con separador de secuencias positiva y negativa (normal, v1 y tiempo real). |
| `dq_unb_pi_vsg_ctrl_SCADA.cus`, `dq_un_pi_vsg_SCADA_rts.cus` | Paneles SCADA (CHIL y tiempo real). |
| `dq_unb_pi_vsg_acg/` | Proyecto CCS generado desde el modelo VSG. |
| `dq_unb_pi_vsg_sec/` | Proyecto CCS generado desde la variante con separador de secuencias. |
| `pi_ol_vs_upi_cc_LINK.tse`, `_v2`, `_v3` | Comparativa PI en lazo abierto frente a control de corriente UPI. |
| `settings_calibrated_LINK.runx`, `_v2.runx` | Configuraciones de ejecución calibradas para esos modelos. |
| `PI_OL_vs_PI_CC_v2023b.slx` | Simulink: PI en lazo abierto frente a control de corriente PI. |
| `PI_VC_vs_UPI_CC_3ph_4w_v2023b.slx` | Simulink: control de tensión PI frente a control de corriente UPI, 3 fases 4 hilos. |
| `PI_VC_vs_UPI_CC_ini.m` | Script de inicialización de los modelos Simulink: parámetros de red (50 Hz, 400 V), filtro LCL, ganancias de corriente, tensión, PLL y VSG. |

## Goose_Protocol/

Scripts Python con Scapy para publicar y recibir tramas GOOSE (IEC 61850-8-1) en capa 2 contra un HIL de Typhoon. Guía detallada función a función en [`Goose_Protocol/README.md`](Goose_Protocol/README.md).

| Archivo | Qué hace |
|---|---|
| `test_python/publisher_goose.py` | Publica cada 2 s una trama GOOSE con un double. |
| `test_python/subscriber_goose.py` | Escucha, decodifica y muestra las tramas GOOSE. |
| `test_python/main.py` | Lanza publicador y suscriptor como subprocesos y los detiene juntos. |
| `Typhoon_python/subscriber_goose.py` | Suscriptor para el HIL real: recibe 8 doubles (Va, Vb, Vc, Ia, Ib, Ic, P, Q). |
| `Typhoon_python/hil_publisher.icd` | ICD que configura el publicador GOOSE de Typhoon con el dataset de 8 valores. |
| `Typhoon_python/test/publisher_goose_8.py` | Publicador de prueba de 8 doubles que sustituye al HIL. |
| `Typhoon_python/test/test_subscriber_8.py` | Tests `unittest` offline del suscriptor (sin red ni permisos de administrador). |
| `Typhoon_python/test/main.py` | Prueba en vivo publicador + suscriptor de 8 valores. |
| `Example_Typhoon/` | Ejemplo de Typhoon: `goose.tse`, panel `goose.cus`, diagrama `goose.svg`, `typhoon_2servers.scd` y metadatos. |

## docs/

| Archivo | Qué es |
|---|---|
| `SUNRISE Summer School HIL VSC.pptx` / `.pdf` | Presentación sobre simulación HIL de convertidores VSC con Typhoon. |
| `SUNRISE Summer School Modeling and control of VSC Part II.pptx` / `Part II-1.pdf` | Modelado y control de VSC (parte II). |
| `SUNRISE Summer School installation configuration CCS.pptx` / `.pdf` | Instalación y configuración de Code Composer Studio. |
| `installation_CCS.pptx` | Versión anterior de la guía de instalación de CCS. |
| `Tema 3. Conversion DC-AC.pdf` | Apuntes de conversión DC-AC (inversores). |

## Estructura de un proyecto CCS auto-generado

Todas las carpetas `*_acg/`, `dq_unb_pi_vsg_sec/`, `dq_STATCOM_react_harm_ctrl/` y `ti_dab/` siguen la misma estructura. Son proyectos para el TMS320F28379D (CPU1, ejecución desde FLASH).

| Archivo | Qué es | ¿Generado? |
|---|---|---|
| `<modelo>.c` / `<modelo>.h` | Lógica del controlador exportada desde el subsistema de Typhoon. | Sí: regenerar desde Typhoon |
| `sp_export_defines.h` | Constantes y defines del subsistema exportado. | Sí |
| `custom_types.h` | Tipos de datos del subsistema exportado. | Sí |
| `types.h` | Tipos básicos de la plataforma. | Andamiaje |
| `main.c` | Inicializa el DSP y registra las funciones de tick de cada tasa del modelo en el scheduler (`TickFunctsArray`, marcado como "DO NOT MODIFY"). | Andamiaje |
| `scheduler.c` / `.h` | Planificador por interrupción de temporizador que llama a cada tick a su tasa. | Andamiaje |
| `serial.c` / `.h` | Comunicación serie con el SCADA (lectura/escritura de variables). | Andamiaje |
| `2837xD_FLASH_lnk_cpu1.cmd` | Script del enlazador (mapa de memoria FLASH/RAM). | Andamiaje |
| `targetConfigs/TMS320F28379D.ccxml` | Configuración del target y la sonda de depuración. | CCS |
| `CPU1_FLASH/` | Salida de compilación de CCS (`.out`, `.map`, objetos, makefiles). | Salida |
| `.ccsproject`, `.cproject`, `.project`, `.settings/`, `.launches/` | Metadatos del proyecto. | CCS |

Compilar y flashear requiere el IDE Code Composer Studio; no hay build por línea de comandos.

## Requisitos y primeros pasos

**Requisitos**

- Typhoon HIL Control Center (Schematic Editor + HIL SCADA). Los scripts usan las rutas de instalación 2025.4 y 2026.2; algunos modelos se guardaron con 2025.4, así que usa esa versión o una posterior.
- Un HIL de Typhoon o Virtual HIL para los modelos de tiempo real.
- Code Composer Studio (11 o 12.1) y una placa TI (F28379D o F28335) para CHIL.
- Python 3 con `typhoon.api` (incluido en la instalación de Typhoon), `pandas`, `numpy`, `matplotlib` y `flask` para `HIL_API/`; `sympy` para `ODE_plant.py`; `scapy` + Npcap para `Goose_Protocol/`.

**Ejecutar una simulación desde Python**

```powershell
cd HIL_API
python main.py                # dashboard interactivo en el navegador
python first_model_python.py  # ejemplo autónomo, sin dashboard
python plot_only.py           # regenerar figuras desde los CSV existentes
```

Detener con `Ctrl+C`; la simulación se detiene de forma controlada. Las rutas de los scripts (`TSE_FILE`, `EXE_PATH`, `BASE_DIR`) son absolutas y apuntan a `C:\workspace\Typhoon_USE` y a la instalación de Typhoon: ajústalas si cambias de PC o de versión.

**Abrir un modelo en Typhoon**

1. Abre el `.tse` en Schematic Editor y compílalo.
2. Para tiempo real/CHIL, abre el panel `.cus` correspondiente en HIL SCADA (o carga el `.runx`).
3. Para CHIL, compila y flashea el proyecto CCS asociado y conecta el DSP al HIL antes de arrancar.
