<script>
	let name = $state('world');
	let count = $state(0);
</script>

<h1>Hello {name}!</h1>

<input bind:value={name} />
<button onclick={() => count += 1}>
	clicks: {count}
</button>

<script>
	let numbers = [1, 2, 3, 4];

	const target = {
  message1: "hello",
  message2: "everyone",
};
const handler1 = {};

const proxy1 = new Proxy(target, handler1);

	const handler2 = {
  get(target, prop, receiver) {
    return "world";
  },
};
	const proxy2 = new Proxy(target, handler2);
	
	function addNumber() {
	numbers.push(numbers.length + 1);
	}
</script>

<p>{proxy2}</p>


<p>{numbers.join(' + ')} = ...</p>

<button onclick={addNumber}>
	Add a number
</button>
