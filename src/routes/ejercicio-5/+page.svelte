<script lang="ts">
	type Fruit = {
		name: string;
		color: string;
	};

	let loading = true;
	let error = '';
	let fruits: Fruit[] = [];

	function getHttpFruits(): Promise<Fruit[]> {
		return new Promise((resolve) => {
			setTimeout(() => {
				resolve([
					{ name: 'Manzana', color: 'Rojo' },
					{ name: 'Banana', color: 'Amarillo' },
					{ name: 'Cereza', color: 'Rojo' },
					{ name: 'Naranja', color: 'Naranja' },
					{ name: 'Uva', color: 'Morado' }
				]);
			}, 1000);
		});
	}
</script>

<h1 class="mb-4 text-2xl font-bold">Ejercicio 3: Peticiones http y listados</h1>

<p>Completa este componente para que:</p>
<ul class="ml-6 list-disc">
	<li>
		Use <code>$state</code> para declarar tres estados reactivos:
		<ul class="ml-4 list-disc">
			<li><code>fruits</code>, inicializado como arreglo vacío de <code>Fruit</code>.</li>
			<li><code>loading</code>, inicializado como <code>true</code>.</li>
			<li><code>error</code>, inicializado como cadena vacía.</li>
		</ul>
	</li>
	<li>
		Importe y use <code>onMount</code> (desde <code>'svelte'</code>):
		<ul class="ml-4 list-disc">
			<li>
				Al montarse el componente, llame a <code>getHttpFruits()</code>, espere la promesa y asigne
				el resultado a <code>fruits</code>, luego ponga <code>loading = false</code>.
			</li>
			<li>
				Si ocurre un error (use <code>try/catch</code>), asigne el mensaje de error a
				<code>error</code>
				y también cambie <code>loading = false</code>.
			</li>
		</ul>
	</li>
	<li>
		En la UI:
		<ul class="ml-4 list-disc">
			<li>
				Si <code>loading</code> es <code>true</code>, mostrar texto “Cargando...” (por ejemplo en
				gris).
			</li>
			<li>Si <code>error</code> no está vacío, mostrar “Error: {error}” en rojo.</li>
			<li>
				De lo contrario, mostrar una lista de frutas con su <code>name</code> y <code>color</code>.
			</li>
		</ul>
	</li>
	<li>
		Use <code>lang="ts"</code> y aplique estilos con TailwindCSS para centrar el contenido, y estilizar
		los estados visuales (grises, rojos, lista agradable).
	</li>
</ul>

<p class="mt-2">
	Estado: {loading
		? 'Cargando...'
		: error
			? `Error: ${error}`
			: `Frutas cargadas: ${fruits.length}`}
</p>
