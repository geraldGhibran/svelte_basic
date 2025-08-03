<script>
  import Logo from "./Logo.svelte";

    console.log("Hello World");
    const name = "Svelte";

    const content = "<p>Hello world</p>"

    
</script>

<style>
    h1 {
        color: red;
    }
</style>

<h1>
    Hello {name.toUpperCase()}!
</h1>

{@html content}

<Logo/>
