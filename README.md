<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-face-aframe.prod.js"></script>
    
    <style>
      body { margin: 0; overflow: hidden; }
      #ui { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); z-index: 100; }
      button { padding: 10px 20px; border-radius: 30px; border: none; background: #ff3e3e; color: white; font-weight: bold; cursor: pointer; }
    </style>
  </head>
  <body>
    <div id="ui">
      <button onclick="alert('화면을 캡처해서 인스타에 공유해주세요!')">챌린지 참여하기</button>
    </div>

    <a-scene mindar-face embedded color-space="sRGB" renderer="colorManagement: true" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      <a-camera active="false" position="0 0 0"></a-camera>

      <a-entity mindar-face-target="anchorIndex: 168">
        <a-plane position="0 0 0" scale="2 2 2" material="shader: standard; color: #ffffff; transparent: true; opacity: 0.5;"
                 animation="property: scale; to: 2.2 2.2 2.2; dir: alternate; dur: 1000; loop: true">
          <a-text value="GO KOREA!" align="center" position="0 0.8 0.1" color="red"></a-text>
        </a-plane>
      </a-entity>
    </a-scene>
  </body>
</html>
