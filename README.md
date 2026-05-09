[killermina.github.io.html](https://github.com/user-attachments/files/27551575/killermina.github.io.html)

<!-- saved from url=(0044)https://killermina.github.io/mi-player-html/ -->
<html foxified=""><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"><script src="./killermina.github.io_files/gdprscript.js.descarga"></script>

<meta name="referrer" content="no-referrer">
	<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<script src="./killermina.github.io_files/jquery.min.js.descarga"></script>
	<script defer="" src="./killermina.github.io_files/cast_sender.js.descarga"></script>
<script src="./killermina.github.io_files/shaka-player.ui.min.js.descarga"></script>
<link href="./killermina.github.io_files/controls.min.css" rel="stylesheet">
	<link href="./killermina.github.io_files/css" rel="stylesheet">
	<link rel="stylesheet" href="./killermina.github.io_files/youtube-theme.css">
	<link rel="stylesheet" type="text/css" href="./killermina.github.io_files/icon">
	<script src="./killermina.github.io_files/crypto-js.js.descarga"></script>

	<script>
	(function(open) {
		XMLHttpRequest.prototype.open = function(method, url, async, user, pass) {
			rewrittenUrl = url;
			open.call(this, method, rewrittenUrl, async, user, pass);
		};
	})(XMLHttpRequest.prototype.open);
	</script>
	<style>
	@import "https://fonts.googleapis.com/css?family=Play:300,400,700";
	@import "https://fonts.googleapis.com/css?family=Monda:300,400,700";
	@import "https://fonts.googleapis.com/css?family=Source+Sans+Pro:300,400,700";
	body {
		position: absolute;
		top: 0;
		bottom: 0;
		right: 0;
		left: 0;
		background-color: #000;
		margin: 0;
		font-family: monda, sans-serif, source sans pro, Helvetica, Arial, sans-serif !important;
		color: #000;
	}
	
	.myDiv {
		/*border: 5px outset red;*/
		background-color: transparent;
		/*text-align: center;*/
		height: 75px;
		width: 100%;
		opacity: 1;
		transition: 0.3s;
		top: 0;
		position: absolute;
	}
	
	.myDiv:hover {
		opacity: 0.3;
	}
	
	img {
		float: left;
		right: 20px;
		/*margin: 30px 30px 30px 0;*/
		margin-left: 30px;
		margin-top: 20px;
	}
	
	#player {
		width: 100vw;
		/*height: 100%;*/
		height: calc(100% - 100px);
		max-height: 100vh;
		max-width: 177.78vh;
		margin: auto;
		position: absolute;
		top: 0;
		bottom: 0;
		left: 0;
		background-color: #000;
		right: 0;
	}
	</style>
<script src="./killermina.github.io_files/cast_sender(1).js.descarga"></script></head>
<body>
	<section id="wrap">
		<div class="youtube-theme">
			<div data-shaka-player-container="" shaka-controls="true" class="shaka-video-container no-cursor"><video autoplay="" autostart="true" data-shaka-player="" poster="/img/tv-static.gif" id="youtube-theme" style="width: 100vw; height: calc(var(--vh, 1vh) * 100);" class="shaka-video"><source src="blob:https://killermina.github.io/c543629e-18f4-43e6-bd32-a68536e83f64" type=""></video><canvas class="shaka-canvas-container"></canvas><canvas class="shaka-vr-canvas-container"></canvas><div class="shaka-controls-container" shown="true"><div class="shaka-scrim-container"></div><div class="shaka-server-side-ad-container"></div><div class="shaka-bottom-controls shaka-no-propagation"><div class="shaka-ad-controls shaka-hidden"><div class="shaka-ad-position shaka-hidden"><span class="shaka-ad-position-span"></span></div><div class="shaka-ad-counter"><span class="shaka-ad-counter-span"></span></div><div class="shaka-skip-ad-container"><div class="shaka-skip-ad-counter shaka-hidden"></div><button type="button" class="shaka-skip-ad-button shaka-hidden shaka-no-propagation" disabled="">Saltar anuncio</button></div></div><div class="shaka-controls-button-panel shaka-show-controls-on-mouse-over"><button type="button" class="shaka-small-play-button material-icons-round shaka-tooltip" aria-label="Reproducir">play_arrow</button><button type="button" class="shaka-current-time" aria-label="Ir al vídeo en directo">- 0:37</button><div class="shaka-spacer" aria-hidden="true"></div><button type="button" class="shaka-mute-button shaka-tooltip" aria-label="Silenciar"><i class="material-icons-round">volume_up</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Silenciar</span><span class="shaka-current-selection-span"></span></label></button><div class="shaka-range-container shaka-volume-bar-container" style="background: linear-gradient(to right, rgb(255, 255, 255) 100%, rgba(255, 255, 255, 0.54) 100%, rgba(255, 255, 255, 0.54) 100%);"><input class="shaka-range-element shaka-volume-bar" type="range" step="any" min="0" max="100" aria-label="Volumen"></div><button type="button" class="shaka-fullscreen-button material-icons-round shaka-tooltip" aria-label="Pantalla completa">fullscreen</button><button type="button" class="shaka-overflow-menu-button shaka-no-propagation material-icons-round shaka-tooltip" aria-label="Más ajustes">settings</button></div><div class="shaka-range-container shaka-seek-bar-container" style="background: linear-gradient(to right, rgb(255, 0, 0) 2.82323%, rgb(255, 0, 0) 2.82323%, rgb(255, 0, 0) 2.82323%, rgba(255, 255, 255, 0.4) 2.82323%, rgba(255, 255, 255, 0.4) 33.5915%, rgba(255, 255, 255, 0.2) 33.5915%);"><div class="shaka-ad-markers"></div><input class="shaka-range-element shaka-seek-bar shaka-no-propagation shaka-show-controls-on-mouse-over" type="range" step="any" min="2947018.1850000154" max="2947057.1840000153" aria-label="Buscar"><div id="shaka-player-ui-thumbnail-container"><img id="shaka-player-ui-thumbnail-image" draggable="false"><div id="shaka-player-ui-thumbnail-time-container"><div id="shaka-player-ui-thumbnail-time"></div></div></div><div id="shaka-player-ui-time-container"></div></div></div><div class="shaka-overflow-menu shaka-no-propagation shaka-show-controls-on-mouse-over shaka-hidden"><button type="button" class="shaka-overflow-button shaka-caption-button shaka-tooltip-status shaka-hidden" aria-pressed="false" aria-label="Subtítulos" shaka-status="Desactivado"><i class="material-icons-round">closed_caption_disabled</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Subtítulos</span><span class="shaka-current-selection-span">Desactivado</span></label></button><button type="button" class="shaka-overflow-button shaka-resolution-button shaka-tooltip-status" shaka-status="Automático" aria-label="Resolución"><i class="material-icons-round">settings</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Resolución</span><span class="shaka-current-selection-span">Automático</span></label></button><button type="button" class="shaka-overflow-button shaka-language-button shaka-tooltip-status shaka-hidden" aria-label="Idioma" shaka-status="Español"><i class="material-icons-round">language</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Idioma</span><span class="shaka-current-selection-span">Español</span></label></button><button type="button" class="shaka-overflow-button shaka-chapter-button shaka-tooltip-status shaka-hidden" aria-label="Capítulos"><i class="material-icons-round">bookmarks</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Capítulos</span><span class="shaka-current-selection-span"></span></label></button><button type="button" class="shaka-pip-button shaka-tooltip" aria-label="Activar el modo imagen en imagen"><i class="material-icons-round">picture_in_picture_alt</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Imagen en imagen</span><span class="shaka-current-selection-span">Desactivado</span></label></button><button type="button" class="shaka-cast-button shaka-tooltip shaka-hidden" aria-pressed="false" aria-label="Enviar..."><i class="material-icons-round">cast</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Enviar...</span><span class="shaka-current-selection-span">Desactivado</span></label></button><button type="button" class="shaka-overflow-button shaka-playbackrate-button shaka-tooltip-status" aria-label="Velocidad de reproducción" shaka-status="1x"><i class="material-icons-round">slow_motion_video</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Velocidad de reproducción</span><span class="shaka-current-selection-span">1x</span></label></button><button type="button" class="shaka-recenter-vr-button shaka-tooltip shaka-hidden" aria-pressed="false" aria-label="Volver a centrar"><i class="material-icons-round">control_camera</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Volver a centrar</span><span class="shaka-current-selection-span"></span></label></button><button type="button" class="shaka-toggle-stereoscopic-button shaka-tooltip shaka-hidden" aria-pressed="false" aria-label="Activar/Desactivar estereoscópica"><i class="material-icons-round">3d_rotation</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Activar/Desactivar estereoscópica</span><span class="shaka-current-selection-span"></span></label></button><button type="button" class="shaka-remote-button shaka-tooltip shaka-hidden" aria-pressed="false" aria-label="Enviar..."><i class="material-icons-round">cast</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Enviar...</span><span class="shaka-current-selection-span"></span></label></button><button type="button" class="shaka-save.video-frame-button shaka-tooltip shaka-hidden" aria-label="Guardar fotograma"><i class="material-icons-round">download</i><label class="shaka-overflow-button-label shaka-overflow-menu-only"><span>Guardar fotograma</span><span class="shaka-current-selection-span"></span></label></button></div><div class="shaka-no-propagation shaka-show-controls-on-mouse-over shaka-settings-menu shaka-hidden shaka-text-languages"><button type="button" class="shaka-back-to-overflow-button" aria-label="Atrás"><i class="material-icons-round">arrow_back_ios_new</i><span>Subtítulos</span></button><button type="button" class="shaka-turn-captions-off-button" aria-selected="true"><span class="shaka-auto-span shaka-chosen-item">Desactivado</span><i class="material-icons-round shaka-chosen-item" aria-hidden="true">done</i></button></div><div class="shaka-no-propagation shaka-show-controls-on-mouse-over shaka-settings-menu shaka-hidden shaka-resolutions"><button type="button" class="shaka-back-to-overflow-button" aria-label="Resolución"><i class="material-icons-round">arrow_back_ios_new</i><span>Resolución</span></button><button type="button" class="explicit-resolution"><span>1080p</span></button><button type="button" class="explicit-resolution"><span>720p</span></button><button type="button" class="explicit-resolution"><span>540p</span></button><button type="button" class="explicit-resolution"><span>432p</span></button><button type="button" class="explicit-resolution"><span>360p</span></button><button type="button" class="explicit-resolution"><span>203p</span></button><button type="button" class="shaka-enable-abr-button" aria-selected="true"><span class="shaka-auto-span shaka-chosen-item">Automático</span><i class="material-icons-round shaka-chosen-item" aria-hidden="true">done</i></button></div><div class="shaka-no-propagation shaka-show-controls-on-mouse-over shaka-settings-menu shaka-hidden shaka-audio-languages"><button type="button" class="shaka-back-to-overflow-button" aria-label="Atrás"><i class="material-icons-round">arrow_back_ios_new</i><span>Idioma</span></button><button type="button" aria-selected="true"><span class="shaka-chosen-item">Español</span><i class="material-icons-round shaka-chosen-item" aria-hidden="true">done</i></button></div><div class="shaka-no-propagation shaka-show-controls-on-mouse-over shaka-settings-menu shaka-hidden shaka-chapters"><button type="button" class="shaka-back-to-overflow-button" aria-label="Atrás"><i class="material-icons-round">arrow_back_ios_new</i><span>Capítulos</span></button></div><div class="shaka-no-propagation shaka-show-controls-on-mouse-over shaka-settings-menu shaka-hidden shaka-playback-rates"><button type="button" class="shaka-back-to-overflow-button" aria-label="Atrás"><i class="material-icons-round">arrow_back_ios_new</i><span>Velocidad de reproducción</span></button><button type="button"><span>0.5x</span></button><button type="button"><span>0.75x</span></button><button type="button" aria-selected="true"><span class="shaka-chosen-item">1x</span><i class="material-icons-round shaka-chosen-item" aria-hidden="true">done</i></button><button type="button"><span>1.25x</span></button><button type="button"><span>1.5x</span></button><button type="button"><span>1.75x</span></button><button type="button"><span>2x</span></button></div></div><div class="shaka-client-side-ad-container shaka-hidden"></div><div class="shaka-spinner-container shaka-hidden"><div class="shaka-spinner"><svg class="shaka-spinner-svg" viewBox="0 0 30 30"><circle class="shaka-spinner-path" cx="15" cy="15" r="14.5" fill="none" stroke-width="1" stroke-miterlimit="10"></circle></svg></div></div><canvas style="position: absolute; top: 0px; left: 0px; pointer-events: none;" width="1366" height="639"></canvas><div class="shaka-text-container" style="text-align: center; display: flex; flex-direction: column; align-items: center; justify-content: flex-end;"></div></div>
		</div>
	</section>
	<script type="text/javascript">
const youtube_theme_manifestUri = 'https://d3kzwqwnq1f7tq.cloudfront.net/out/v1/25ca218d53194065bedf6d998ace462e/index.mpd?dvr_window_length=30';
async function init() {
  const video = document.getElementById('youtube-theme');
    const ui = video['ui'];
    const config = {
      'seekBarColors': {
        base: 'rgba(255,255,255,.2)',
        buffered: 'rgba(255,255,255,.4)',
        played: 'rgb(255,0,0)',
      }
    }
   ui.configure(config);

    const controls = ui.getControls();
    const player = controls.getPlayer();
    player.configure({
  drm                               : {
  clearKeys                         : {
  // 'key-id-in-hex'                : 'key-in-hex',
"1c62a216a5fe423f959cb1ca02f62d83":  "54f2fdc83c1da33cd9269bf21e08218c" ,
    }
  }
});

  // Attach player and ui to the window to make it easy to access in the JS console.
  window.player = player;
  window.ui = ui;

  // Listen for error events.
  player.addEventListener('error', onPlayerErrorEvent);
  controls.addEventListener('error', onUIErrorEvent);

    try {
      await player.load(youtube_theme_manifestUri);
    } catch (error) {
      onPlayerError(error);
    }
function onPlayerErrorEvent(errorEvent) {
  // Extract the shaka.util.Error object from the event.
  onPlayerError(event.detail);
}

function onPlayerError(error) {
  // Handle player error
  console.error('Error code', error.code, 'object', error);
}

function onUIErrorEvent(errorEvent) {
  // Extract the shaka.util.Error object from the event.
  onPlayerError(event.detail);
}

function initFailed(errorEvent) {
  // Handle the failure to load; errorEvent.detail.reasonCode has a
  // shaka.ui.FailReasonCode describing why.
  console.error('Unable to load the UI library!');
}
    // TODO find a way to do this without jquery. -___- or find a way to replace them CSS. maybe usering :after  
    $('.shaka-overflow-menu-button').html('settings');
    $('.shaka-back-to-overflow-button .material-icons-round').html('arrow_back_ios_new');
}
document.addEventListener('shaka-ui-loaded', init);
// Listen to the custom shaka-ui-load-failed event, in case Shaka Player fails
// to load (e.g. due to lack of browser support).
document.addEventListener('shaka-ui-load-failed', initFailed);
</script>



<div id="vite" data-v-app=""><!----></div></body><div class="twell-caa"><template shadowrootmode="open">
    <style>
    @import url("chrome-extension://adlpodnneegcnbophopdmhedicjbcgco/caa/styles.css");
    </style>
    <div id="twell-caa" data-v-app=""><!----></div></template></div></html>
