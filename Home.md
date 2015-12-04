<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<title></title>
	</head>
	<body>
	</body>
	<script src="../build/three.js"></script>
	<script src="../examples/js/controls/OrbitControls.js"></script>
	<script src="../examples/js/shaders/FresnelShader.js"></script>
	<script>
		var camera ,scene,renderer;
		var controls;
		var dLight;
		var spheres=[];		
		
		var windowHalfX = window.innerWidth / 2;
		var windowHalfY = window.innerHeight / 2;
		var mouseX = 0, mouseY = 0;
//		document.addEventListener( 'mousemove', onDocumentMouseMove, false );

		init();
		animate();
		render();
		
		function init(){
				var container = document.createElement( 'div' );
				document.body.appendChild( container );
				
				scene=new THREE.Scene();
				scene.add(new THREE.AxisHelper(200));
				
				//camera
				camera=new THREE.PerspectiveCamera(45,(window.innerWidth/window.innerHeight),1,1e10);
				camera.position.set(200,100,0);

				camera.lookAt(scene.position);
				scene.add(camera);
				
				// Mouse control
				controls = new THREE.OrbitControls( camera);
				controls.target.set( 0, 2, 0 );

				
				//light
				scene.add(new THREE.AmbientLight(0xffffff));
				
				dLight=new THREE.DirectionalLight(0x2b2b2b);
				dLight.position.set(1,1,-2);
				scene.add(dLight);

				
				//renderer
				renderer=new THREE.WebGLRenderer();
				renderer.setClearColor(0x2b2b2b);
				renderer.setSize(window.innerWidth,window.innerHeight);
				container.appendChild(renderer.domElement);
				renderer.render(scene,camera);
				
				//mesh
								var geometry = new THREE.SphereGeometry( 100, 32, 16 );

				var path = "../examples/textures/cube/Park2/";
				var format = '.jpg';
				var urls = [
						path + 'posx' + format, path + 'negx' + format,
						path + 'posy' + format, path + 'negy' + format,
						path + 'posz' + format, path + 'negz' + format
					];


				var textureCube = THREE.ImageUtils.loadTextureCube( urls );
				textureCube.format = THREE.RGBFormat;
				var shader = THREE.FresnelShader;
				var uniforms = THREE.UniformsUtils.clone( shader.uniforms );

				uniforms[ "tCube" ].value = textureCube;

				var parameters = { fragmentShader: shader.fragmentShader, vertexShader: shader.vertexShader, uniforms: uniforms };
				var material = new THREE.ShaderMaterial( parameters );

				for ( var i = 0; i < 200; i ++ ) {

					var mesh = new THREE.Mesh( geometry, material );

					mesh.position.x = Math.random() * 10000 - 5000;
					mesh.position.y = Math.random() * 10000 - 5000;
					mesh.position.z = Math.random() * 10000 - 5000;

					mesh.scale.x = mesh.scale.y = mesh.scale.z = Math.random() * 3 + 1;

					scene.add( mesh );

					spheres.push( mesh );

				}

				scene.matrixAutoUpdate = false;
				
//				window.addEventListener( 'resize', onWindowResize, false );
		}
		function animate(){
			requestAnimationFrame(animate);
			render();
			controls.update();
		}
		function render(){
			var timer = 0.0001 * Date.now();

//				camera.position.x += ( mouseX - camera.position.x ) * .01; 
//				camera.position.y += ( - mouseY - camera.position.y ) * .01;
//
//				camera.lookAt( scene.position );

//				cameraCube.rotation.copy( camera.rotation );

				for ( var i = 0, il = spheres.length; i < il; i ++ ) {

					var sphere = spheres[ i ];

					sphere.position.x = 5000 * Math.cos( timer + i );
					sphere.position.y = 5000 * Math.sin( timer + i * 1.1 );

				}

				renderer.clear();
			renderer.render(scene,camera);
		}
		
					function onDocumentMouseMove( event ) {

				mouseX = ( event.clientX - windowHalfX ) * 10;
				mouseY = ( event.clientY - windowHalfY ) * 10;

			}
	</script>
</html>
