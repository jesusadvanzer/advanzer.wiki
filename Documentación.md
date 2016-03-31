# Explicación Controladores, Modelos, Vistas
## Controladores
> ###Main.php
En éste controlador se manejan las funciones de envío de recordatorios durante el proceso de evaluación, login, logout e historial.
>> ####index()
Primero se valida si hay sesión activa <pre>$this->valida_sesion();</pre> la cual contiene el código: <pre>if($this->session->userdata('id') == "")
    redirect('login');</pre> que en resumen es que si no existe sesión registrada redirige al login y si existe sesión activa carga la información del colaborador, de la evaluación (si existe) y renderea lo anterior en la vista <i>main/index</i><pre>$data['colaborador'] = $this->user_model->searchById($this->session->userdata('id'));
$data['evaluacion'] = $this->evaluacion_model->getEvaluacionAnual();
$this->layout->view('main/index', $data);</pre>
Se carga la información del Colabrador y se consulta si tiene solicitudes pendientes por autorizar al igual que las solicitudes propias pendientes por resolver<pre>$data['auth_pendientes'] = $this->user_model->solicitudes_pendientes($this->session->userdata('id'));
    	$cont=0;
    	foreach ($data['auth_pendientes'] as $solicitud)
    		if(!in_array($solicitud->estatus,array(0,3,4)) || $solicitud->desde == (String)date('Y-m-d'))
    			$cont++;
    	$data['solicitudes_pendientes'] = $this->user_model->solicitudesByColaborador($this->session->userdata('id'));
    	$data['cont_pendientes']=$cont;
    	$cont=0;
    	foreach ($data['solicitudes_pendientes'] as $solicitud)
    		if(in_array($solicitud->estatus,array(1,2)))
    			$cont++;
    	$data['cont_solicitudes']=$cont;
    	$cont=0;
		foreach ($data['solicitudes_pendientes'] as $solicitud)
    		if(in_array($solicitud->estatus,array(1,2)))
				$cont++;
		$data['cont']=$cont;</pre>Se hace lo mismo para las requisiciones<pre>$data['requisiciones'] = $this->requisicion_model->getByColaborador($this->session->userdata('id'));
    	$data['requisiciones_pendientes'] = $this->requisicion_model->getPendientesByColaborador($this->session->userdata('id'));</pre>

>> ####login()
Se incluye código para utilizar la api de google incluyendo los datos del proyecto creado en Google Developer Console y unas validaciones propias de la api:<pre>include_once APPPATH . "libraries/google-api-php-client-master/src/Google/autoload.php";
include_once APPPATH . "libraries/google-api-php-client-master/src/Google/Client.php";
include_once APPPATH . "libraries/google-api-php-client-master/src/Google/Service/Oauth2.php";
// Store values in variables from project created in Google Developer Console
$client_id = '904111204763-9c015hanptq9jehs8nj57at4joqfroe1.apps.googleusercontent.com';
$client_secret = '49DbvsMqY6-8dTCnlXJrIp-C';
$redirect_uri = base_url('auth');
$simple_api_key = 'AIzaSyBhG2aM8BVUvRNXRypylxu4XJBIYLWtdyQ';
// Create Client Request to access Google API
$client = new Google_Client();
$client->setApplicationName("Auth");
$client->setClientId($client_id);
$client->setClientSecret($client_secret);
$client->setRedirectUri($redirect_uri);
$client->setDeveloperKey($simple_api_key);
$client->addScope("https://www.googleapis.com/auth/userinfo.email");
// Send Client Request
$objOAuthService = new Google_Service_OAuth2($client);
// Add Access Token to Session
if (isset($_GET['code'])) {
	$client->authenticate($_GET['code']);
	$_SESSION['access_token'] = $client->getAccessToken();
	$redirect = 'http://' . $_SERVER['HTTP_HOST'] . $_SERVER['PHP_SELF'];
	header('Location: ' . filter_var($redirect, FILTER_SANITIZE_URL));
}
// Set Access Token to make Request
if (isset($_SESSION['access_token']) && $_SESSION['access_token'])
	$client->setAccessToken($_SESSION['access_token']);
else
	$authUrl = $client->createAuthUrl();</pre> luego de obtener el acceso a la api se debe obtener el token el cual se utiliza para registrar la sesión del colaborador y redirigimos al index: <pre>// Get User Data from Google and store them in $data
if ($client->getAccessToken()) {
	/*$NewAccessToken = json_decode($_SESSION['access_token']);
	$client->refreshToken($NewAccessToken->access_token);*/
	$userData = $objOAuthService->userinfo->get();
	$email = $userData->email;
	$result=$this->user_model->do_login($email);
	if ($result) {
		$_SESSION['access_token'] = $client->getAccessToken();
		$sess_array = array(
			'id'=>$result->id,
    			'nombre'=>$result->nombre,
    			'email'=>$result->email,
    			'foto' =>$result->foto,
    			'empresa'=>$result->empresa,
    			'posicion' =>$result->nivel_posicion,
    			'area' =>$result->area,
    			'direccion'=>$result->direccion,
    			'tipo'=>$result->tipo,
    			'periodo_edicion'=>$periodo_edicion
    		);
    		$data['email'] = $result->email;
    		$this->session->set_userdata($sess_array);
	}else{
		echo"<script>alert('Credenciales Inválidas');</script>";
		unset($_SESSION['access_token']);
	}
	$this->layout->title('Advanzer - Bienvenido');
} else {
	$authUrl = $client->createAuthUrl();
	$data['authUrl'] = $authUrl;
}</pre>

>> ####historial()
Se consulta el historial de desempeño del colaborador y se muestra

>> ####logout()
Se borra el registro de la sesión y el token de acceso de google: <pre>unset($_SESSION['access_token']);
$this->session->userdata=array();</pre>

>> ####check_evaluation_period()
Es la función que revisa diariamente si hay evaluaciones por cerrar y en caso de ser evaluación tipo anual se genera el reporte para la junta anual y se envía a Capital Humano.

>> ####sendMail()
Se utiliza para enviar notificaciones a Capital Humano cuando se adjuntan archivos de respaldo de <i>Compromisos Internos</i> en el Proceso de Evaluación Anual

>> ####exportAnualFile()
Genera el archivo en Excel que concentra los resultados durante el proceso de Evaluación Anual y se envía a Capital Humano. Se utiliza la librería PHPExcel definida en el directorio application/libraries/Excel.php con el código:<pre><?php if (!defined('BASEPATH')) exit('No direct script access allowed');
include_once APPPATH.'third_party/PHPExcel.php';
class Excel extends PHPExcel{
	public function __construct() {
		parent::__construct();
	}
}</pre> al importar la librería en el directorio third_party y tener acceso a él vía web.

>> ####recordatorioEvProyecto()
Según la política, se ejecuta de lunes a viernes y se encarga de enviar notificaciones al líder de cada proyecto que aún no haya enviado sus asignaciones.

>> ####recordatorioEvAnual()
Según la política, se ejecuta el primer y último día de la evaluación enviando notificación a todo aquel colaborador que tenga evaluaciones pendientes de enviar.

>> ####recordatorioDiario()
Según la política, se ejecuta todos los lunes, envía notificación a todo aquél colaborador que tenga evaluaciones de enviar.

>> ####enviaRecordatorio()
Se encarga de enviar la notificación de los recordatorios

>> ####historial()
Carrga la información correspondiente al historial de evaluación del colaborador y lo muestra en la vista <i>main/historial</i>

>> ####load_historial()
Se utiliza junto con load_graph mediante la llamada ajax de la vista <i>main/historial</i> y regresa contenido html para mostrar al usuario:
vista:<pre>\<select class="form-control" style="max-width:160px;" id="anio">
	\<option selected disabled>- Selecciona año -</option>
	<?php foreach($info as $evaluacion): ?>
		\<option><?= $evaluacion->anio;?></option>
	<?php endforeach; ?>
\</select>
\<div id="graph">\</div>
\<script>
$(document).ready(function() {
	function loadData(data){
		$('#graph').highcharts({
			colors: [color],
			chart: {
				type: 'column',
				style: {
					fontFamily: titleFont
				}
			},
			title: {
				text: 'Resultados 360°'
			},
			xAxis: {
				categories: data.categories
			},
			yAxis: {
				min: 0,
				max: 6,
				title: {
					text: 'Media Ponderada'
				},
				stackLabels: {
					enabled: false,
					style: {
						fontWeight: 'bold',
						color: (Highcharts.theme && Highcharts.theme.textColor) || 'gray'
					}
				}
			},
			legend: {
				align: 'right',
				x: -30,
				verticalAlign: 'top',
				y: 25,
				floating: true,
				backgroundColor: (Highcharts.theme && Highcharts.theme.background2) || 'white',
				borderColor: '#CCC',
				borderWidth: 1,
				shadow: false
			},
			tooltip: {
				formatter: function () {
					return '<b>' + this.x + '</b><br/>' +
					'Total: ' + this.point.stackTotal;
				}
			},
			plotOptions: {
				column: {
					stacking: 'normal',
					dataLabels: {
						enabled: false,
						color: (Highcharts.theme && Highcharts.theme.dataLabelsColor) || 'white',
						style: {
							textShadow: '0 0 3px black'
						}
					}
				}
			},
			series: [{
				name: data.name,
				data: data.data
			}]
		});
	}
	$("#anio").change(function() {
		$("#anio option:selected").each(function() {
			anio = $('#anio').val();
		});
		$.ajax({
			type: 'post',
			url: "<?= base_url('main/load_historial');?>",
			data: {anio : anio},
			beforeSend: function (xhr) {
				$('#result').hide();
				$('#resultados').hide();
				$('#cargando').show();
			},
			success: function(data) {
				$('#cargando').hide();
				$("#result").show().html(data);
			}
		});
		$.ajax({
			type: 'post',
			url: "<?= base_url('main/load_graph');?>",
			data: {anio : anio},
			async: true,
			dataType: "json",
			beforeSend: function(xhr) {
				$('#tbl').hide('slow');
				$('#datos').html('');
				$('#chart').hide('slow');
			},
			success: function (data) {
				console.log(data.data);
				$('#resultados').show('slow');
				if(data.data != undefined){
					$('#chart').show('slow');
					loadData(data);
				}else
					$('#chart').hide('slow');
				$('#datos').html(data.justificacion);
				if(data.justificacion != undefined)
					$('#tbl').show('slow');
			},
			error: function(data) {
				console.log(data.responseText);
			}
		});
	});
});
\<script></pre>

>> ####vacation_expired()
Revisa vacaciones expiradas y las elimina de base de datos

>> ####vacation_register()
Revisa fechas de ingreso y registra los días y su fecha de vencimiento en base de datos

>> ####solicitud_expired()
Revisa plazo(30 días) desde el último seguimiento a las solicitudes y si no se han resuelto las cancela

>> ####inicia_vacaciones()
Revisa vacaciones autorizadas y las descuenta de base de datos de cada colaborador

> ###Area.php
En éste controlador se administran las Áreas de la organización.

> ###Indicador.php
Admministrar los indicadores

> ###Competencia.php
En éste controlador se administran las Competencias ligadas a los Indicadores del Modelo de Gestión de Desempeño.
>> ####add_comportamiento()
Se llama por ajax de la vista <i>competencia/detalle</i> para agregar un comportamiento a determinada competencia, similar al método del_comportamiento.

>> ####del_posicion_comportamiento()
También por ajax de la vista <i>competencia/detalle</i> para desasociar una posición de tal comportamiento, en contraparte del método add_posicion_comportamiento

> ###Dominio.php
Se administran los dominios

> ###Objetivo.php
Administrar las repsonsabilidades funcionales que corresponden a determinado área y posición
>> ####update_metrica()
Esta función actualiza la métrica bajo la cual se califica determinada responsabilidad
>> ####update_peso()
El método actualiza el porcentaje que aplica sobre cierta posición en específico, al igual que el método asigna_peso()

> ###Posicion.php
Administra las posiciones y sus relaciones con los tracks existentes en la corporación

> ###Track.php
Administrar tracks de la corporación

> ###User.php
Administrar los colaboradores y sus accesos al sistema

> ###Evaluacion.php
Administrar el proceso de vida de las evaluaciones: asignaciones, períodos, etc.
>> ####index()
Lista todos los colaboradores que serán evaluados
>> ####proyecto()
Lista las evaluaciones que se pueden gestionar, que no ha pasado su vigencia
>> ####gestionar()
guarda la información de la evaluación y regenera las asignaciones cuando son proyectos
>> ####registrar()
registra nueva evaluación y autogenera las asignaciones pertinentes
>> ####detalle_asignacion()
Muestra el detallado/respuestas de una asignación en específico
>> ####updateFeedback()
Guarda la información primera del encargado de feedback sobre cierto colaborador
>> ####updateEstatusFeedback()
guarda los compromisos una vez que se reunió con el colaborador y cambia sus estatus a enviado, habilitando al mismo tiempo que dicho colaborador pueda entrar a revisarlo y firmarlo de enterado. A su vez funciona para firmarlo por parte del colaborador y cambiar su estatus a enterado/leído.
>> ####asigna_ci()
Asigna el cumplimiento o no de los compromisos internos cuando el capturista de CI los edita
>> ####asigna_rating()
Guarda los resultados cuando el administrador edita los resultados finales para dar pie al proceso de feedback
>> ####load_competencias()
Llamada ajax para refrescar la información del perfl de evaluación, igual que la función load_perfil()
>> ####perfil()
Carga inicial del perfil del colaborador loggeado
>> ####guardar_avance()
Llamada ajax para guardar respuestas en tiempo real, comportamientos/responsabilidades/competencias.
Similar a guardar_avanceProyecto()
>> ####finalizar_evaluacion()
Obtiene comentarios generales de la asignación y la finaliza, calcula resultados globales de evaluación (cuando es anual) y actualiza los resultados del colaborador.
>> ####guarda_evaluadores()
Obtiene la lista de las asignaciones a registrar y las que se deben eliminar
>> ####evaluar()
Carga la lista de tus asignaciones cuando está vigente la evaluación, si está vencida redirige al colaborador loggeado a continuar con el proceso de feedback
>> ####aplicar()
Evalúa el tipo de evaluación y muestra el formulario indicado (anual o 360)
>> ####evaluaciones()
Lista los colaboradores asignados a evaluación anual para asignarles o cambiar a sus evaluadores
>> ####por_evaluador()
Lista a los evaluadores, sus progresos y resultados por asignacion
>> ####pendientes()
Lista todas las evaluaciones que están pendientes o en proceso de enviar
>> ####load_pendientes()
Llamada ajax para filtrado de evaluaciones pendientes y en proceso
>> ####defineFeedback()
Lista asignaciones a dar feedback y el propio del colaborador loggeado
>> ####resumen()
Herramienta de resumen para gerentes y superiores que tengan subordinados y ver en tiempo real su desempeño 360
>> ####getResumenByColaborador()
obtener resultado en tiempo real de gerentes o superiores de evaluación 360 para graficar y dibujar tabla de comentarios
>> ####captura()
Sube al servidor archivos de respaldo de Compromisos Internos durante el proceso de evaluación y envía el archivo adjunto vía correo electrónico a Capital Humano

> ###Requisición.php
>> ####index()
Muestra el listado de las requisiciones levantadas o las que tiene pendiente de aprobar
>> ####ver()
Muestra el detalle de la requisición y la distingue si es de Adv/Ent o si es de Colocación Externa, se puede administrar desde la vista de cada tipo de requisición
>> ####choose()
Pre pantalla para levantar requisición
>> ####nueva() y nueva_externa()
Formulario de captura de nuevas requisiciones
>> ####guardar()
Guarda la información en BD dependiendo del tipo de requisición y envía respectiva notificación
>> ####update()
Actualiza la información realizada por la persona que levante la requisición y envía la notificación pertinente por correo
>> ####react()
Vuelve a activar la requisición que se ha puesto en estatus "Stand By" y envía notificación a colaborador que requisita o área de Capital Humano según corresponda
>> ####set_costo()
Se usa para registrar Costo Propuesta en requisiciones de colocación externa y envía notificación pertinente
>> ####ch_estatus()
Modifica el estatus mediante llamada AJAX y notifica por correo al siguiente dentro del proceso de cada requisición
>> ####rechaza()
Rechazar/Cancelar requisición y notificar
>> ####cerrar()
Cierra la requisición y notifica al colaborador que requisita
>> ####sendMail()
Envía el mensaje que pasa por parámetro a el(los) destinatario(s)
>> ####check_to_cancel()
Al igual que las requisiciones, verifica cuando no se le haya dado seguimiento a la requisición dentro de un plazo(30 días) y la cancela
>> ####exportar()
Escoge cual formato exportar dependiendo el tipo de la requisición

> ###Servicio.php
>> ####historial()
Carga todas las solicitudes del colaborador en base al tipo solicitado  - EL render va dentro del easy-modal
>> ####ver()
Muestra el detalle de la solicitud y permite administrarla - El render va dentro del easy-modal
>> ####resolver()
Muestra el detalle de la solicitud y permite resolver la solicitud (autorizar o rechazar)- El render va dentro del easy-modal
>> ####formato_comprobacion()
>> ####getViaticosInfo()
Cargar información de despósito del anticipo por centro de costo
>> ####viaticos_gastos()
Políticas de Viáticos y Comprobación de Gastos
>> ####permiso()
Políticas de Permisos de Ausencia
>> ####solicitudes()
Carga las solicitudes que ha registrado el colaborador
>> ####solicitudes_pendientes()
Carga las solicitudes pendientes de resolver
>> ####vacaciones()
Políticas de Vacaciones y Cálculo de días generados del año en curso<pre>$ingreso=new DateTime($result->fecha_ingreso);
		$hoy=new DateTime(date('Y-m-d'));
		$diff = $ingreso->diff($hoy);
		switch($diff->y){
			case 0:
				$dias=0;
				$dias2=6;
				$disponibles=floor(($diff->days-($diff->y*365))*6/365);
				break;
			case 1:
				$dias=6;
				$dias2=8;
				break;
			case 2:
				$dias=8;
				$dias2=10;
				break;
			case 3:
				$dias=10;
				$dias2=12;
				break;
			case 4:case 5:case 6:case 7:case 8:
				$dias=10;
				$dias2=14;
				break;
			case 9:case 10:case 11:case 12:case 13:
				$dias=14;
				$dias2=16;
				break;
			case 14:case 15:case 16:case 17:case 18:
				$dias=16;
				$dias2=18;
				break;
			case 19:case 20:case 21:case 22:case 23:
				$dias=18;
				$dias2=20;
				break;
			default:
				$dias=20;
				$dias2=22;
				break;
		}
		$result->disponibles=floor(($diff->days-($diff->y*365))*$dias2/365);
		$result->extra=$dias2-$result->disponibles;
		$result->de_solicitud=0;
		if($dias_disponibles=$this->solicitudes_model->getDiasDisponibles($result->id)){
			$result->de_solicitud=$dias_disponibles;
			$result->disponibles += (int)$dias_disponibles;
		}
		$result->acumulados=$this->solicitudes_model->getAcumulados($result->id);</pre
>> ####cambia_estatus_comprobante()
Actualiza la aceptación o rechazo del comprobante cargado en la solicitud de comprobación de gastos
>> ####registra_solicitud()
Registra e identifica el tipo de solicitud para ligarla con otras tablas, por ejemplo:
Detalle_Viaticos cuando la solicitud es de Víaticos, Comprobantes si es solicitud de Comprobación de Gastos de Viaje
Carga los archivos adjuntos a las solicitudes y envía notificación por correo electrónico
>> ####autorizar_solicitud()
Autoriza la solicitud, identifica el estatus nuevo y notifica por correo electrónico
>> ####confirmar_anticipo()
Guarda el anticipo para la Solicitud de Viáticos
>> ####rechazar_solicitud()
Guarda la información de rechazo y notifica por correo electrónico al que corresponde
>> ####sendMail()
Envía el mensaje a los destinatarios solicitados por parámetro
>> ####actualiza_dias_disponibles()
actualiza los días de las solicitudes de vacaciones que inician el período y que han sido autorizadas
>> ####genera_excel()
Exporta el detalle de las solicitudes de Viáticos
>> ####leeXML()
Recibe la factura y la interpreta, regresa el json de los datos relevantes para la Comprobación de Gastos de Viaje