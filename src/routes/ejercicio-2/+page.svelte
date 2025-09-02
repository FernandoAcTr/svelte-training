<script lang="ts">
	//
</script>

<h1 class="mb-4 text-2xl font-bold">Ejercicio 2: Reactividad, derivados</h1>

<p>Completa este componente para que:</p>
<ul class="ml-6 list-disc">
	<li>
		Use <code>$state</code> para declarar dos estados reactivos: <code>count</code> y
		<code>step</code>, inicializados en 0 y 1 respectivamente.
	</li>
	<li>
		Use <code>$derived</code> para declarar <code>doubleCount</code> como el doble del
		<code>count</code>.
	</li>
	<li>
		Use <code>$effect</code> para mostrar en consola (<code>console.log</code>) el mensaje "<code
			>Count changed: X</code
		>" cada vez que cambie <code>count</code>.
	</li>
	<li>
		Cree botones para:
		<ul class="ml-4 list-disc">
			<li>Incrementar el <code>count</code> por <code>step</code>.</li>
			<li>Decrementar el <code>count</code> por <code>step</code>.</li>
			<li>
				Ajustar <code>step</code> (por ejemplo, con un campo numérico): para definir cuánto se suma o
				resta.
			</li>
		</ul>
	</li>
	<li>
		Las salidas visibles deben incluir:
		<ul class="ml-4 list-disc">
			<li>Valor actual de <code>count</code>.</li>
			<li>Valor de <code>doubleCount</code>.</li>
			<li>Campo para cambiar <code>step</code>.</li>
		</ul>
	</li>
	<li>
		Se use <code>lang="ts"</code> y estilos con TailwindCSS para centrar todo y estilizar botones e inputs.
	</li>
</ul>

Valores:
<p class="mt-2">Count: {0} — Double: {0}</p>
