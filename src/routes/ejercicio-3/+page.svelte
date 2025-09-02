<script lang="ts">
	let filteredItems: string[] = [];
</script>

<h1 class="mb-4 text-2xl font-bold">Ejercicio 3: Reactividad, efectos</h1>

<p>Completa este componente para que:</p>
<ul class="ml-6 list-disc">
	<li>
		Use <code>$state</code> para declarar un arreglo reactivo <code>items</code>, inicializado como
		una lista de strings (por ejemplo: ["Manzana", "Banana", "Cereza"]).
	</li>
	<li>
		Agregue un <code>input</code> para que el usuario pueda escribir un término de búsqueda libre (<code
			>searchTerm</code
		>, inicializado como cadena vacía).
	</li>
	<li>
		Use <code>$derived</code> para crear un arreglo <code>filteredItems</code> que contenga solo los
		elementos de <code>items</code> que incluyan el <code>searchTerm</code> (con coincidencias parciales,
		sin distinguir mayúsculas/minúsculas).
	</li>
	<li>
		Cree un <code>button</code> que, al hacer clic, agregue el valor del <code>searchTerm</code> (si
		no está vacío) al arreglo <code>items</code>.
	</li>
	<li>
		Use <code>$effect</code> para mostrar en consola (console.log) un mensaje como "<code
			>Items actualizados: [ ... ]</code
		>" cada vez que cambie el arreglo <code>items</code>.
	</li>
	<li>
		En la UI, debe mostrarse:
		<ul class="ml-4 list-disc">
			<li>Un campo de entrada para el término de búsqueda</li>
			<li>Botón para agregar el ítem</li>
			<li>Lista de <code>filteredItems</code> que se actualiza automáticamente</li>
		</ul>
	</li>
	<li>
		Use <code>lang="ts"</code> y aplica estilos con TailwindCSS para centrar el contenido, estilizar
		el input y botón, y hacer la lista visualmente agradable.
	</li>
</ul>

<p class="mt-2">Items mostrados: {filteredItems.length}</p>
