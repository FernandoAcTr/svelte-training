<script lang="ts">
	let message = 'Hola Mundo';
</script>

<h1 class="mb-4 text-2xl font-bold">Ejercicio 3: Ciclo de vida</h1>

<p>Completa este componente para que:</p>
<ul class="ml-6 list-disc">
	<li>
		Use <code>$state</code> para declarar un estado reactivo <code>message</code>, inicializado como
		cadena vacía.
	</li>
	<li>
		Use <code>onMount</code> (importado desde <code>'svelte'</code>) para que al montarse el
		componente:
		<ul class="ml-4 list-disc">
			<li>
				Simule (sin llamada real) una obtención de datos que demora: por ejemplo, use <code
					>setTimeout</code
				>
				para asignar <code>message = "Datos cargados"</code> después de 1 segundo.
			</li>
		</ul>
	</li>
	<li>
		Cree un párrafo que muestre <code>message</code>, inicialmente mostrando
		<code>“Cargando…”</code>
		hasta que se actualice a <code>“Datos cargados”</code>.
	</li>
	<li>
		Se use <code>lang="ts"</code> y estilos con TailwindCSS para centrar el contenido, y estilizar el
		texto (por ejemplo, texto gris mientras carga y texto verde al cargado).
	</li>
</ul>

<p class="mt-2">Mensaje actual: {message}</p>
