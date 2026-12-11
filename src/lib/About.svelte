<script>
    import teamportrait from "$lib/assets/TeamPortrait.png";
    import SocialLinks from "./atoms/SocialLinks.svelte";
</script>

<div class="container">
    <img class="logo" src={teamportrait} alt="Brainflick" />
    <h1>Hey there!</h1>
    <p>
        We are Brainflick, an indie game studio based in Zurich, Switzerland, founded by Robin Welmers and Manuel Ineichen in 2025. Together, we create small games that make you think!
    </p>
    <div class="socials">
        <SocialLinks />
    </div>
</div>

<style lang="scss">
    .container {
        width: min(100%, $column-width);
        text-align: center;
    }

    .logo {
        display: block;
        width: min(100%, 24rem);
        height: auto;
        margin: 0 auto 3rem;
    }

    p {
        font-size: 1.25rem;
    }

    .socials {
        display: flex;
        justify-content: center;
        margin-top: 1.5rem;
    }
</style>