# Explicación Controladores, Modelos, Vistas
## Controladores
> ###Main.php
En éste controlador se manejan las funciones de envío de recordatorios durante el proceso de evaluación, login, logout e historial.
>> ####index()
Primero se valida si hay sesión activa <pre>$this->valida_sesion();</pre> la cual contiene el código: <pre>if($this->session->userdata('id') == "")
    redirect('login');</pre> que en resumen es que si no existe sesión registrada redirige al login y si existe sesión activa carga la información del colaborador, de la evaluación (si existe) y renderea lo anterior en la vista <i>main/index</i><pre>$data['colaborador'] = $this->user_model->searchById($this->session->userdata('id'));
$data['evaluacion'] = $this->evaluacion_model->getEvaluacionAnual();
$this->layout->view('main/index', $data);</pre>