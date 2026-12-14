<script>
    import { writable } from "svelte/store";
    import Periods from "./Periods.svelte";
    import Period from "./Period.svelte";
    import { fade } from "svelte/transition";
    import Dashboard from "./Dashboard.svelte";

    const started = writable(false);

    const defaultKeywords = { keywords: "final", version: "0.7.0" };
    export const settings = getSettings();

    function getSettings() {
        const defaults = { version: defaultKeywords.version, zeros: "no", developer: "off", mode: "default", keywords: defaultKeywords.keywords, edited: false };
        const { set, subscribe, update } = writable({ ...defaults });
        
        function init() {
            const saved = localStorage.getItem("aeries-grades+-settings");

            if(saved) {
                set({ ...defaults, ...JSON.parse(saved) });
            }
        }

        function setSettings(settings) {
            localStorage.setItem("aeries-grades+-settings", JSON.stringify(settings));
            set(settings);
        }

        return {
            set: setSettings,
            subscribe: subscribe,
            init: init
        }
    }

    $: {
        if($settings.version != defaultKeywords.version) {
            if(!$settings.edited) {
                $settings.keywords = defaultKeywords.keywords;
            }
            $settings.version = defaultKeywords.version;
        } else {
            const isEdited = $settings.keywords != defaultKeywords.keywords;
            if($settings.edited != isEdited) {
                $settings.edited = isEdited;
            }
        }
    }

    let current = "";

    function start() {
        if(document.location.href.includes("Dashboard.aspx")) {
            current = "Dashboard";
        } else {
            current = document.querySelector(".AeriesFullPageParentNavSubLinkMenu > .CurrentPage").innerText;
        }

        $started = true;

        const main = document.getElementById("AeriesFullPageContent");

        onClassChange(main, () => {
            const page = document.getElementById("AeriesFullPageContent");

            open = page.className.includes("blur");
        });

        const top = document.createElement("div");

        top.setAttribute("id", "aeriesgradesplus-top");

        main.insertAdjacentElement("afterbegin", top);

        settings.init();
    }

    let open = false;
    
    function onClassChange(node, callback) {
        let lastClassString = node.classList.toString();

        const mutationObserver = new MutationObserver((mutationList) => {
            for (const item of mutationList) {
                if (item.attributeName == "class") {
                    const classString = node.classList.toString();

                    if (classString != lastClassString) {
                        callback(mutationObserver);
                        lastClassString = classString;
                        break;
                    }
                }
            }
        });

        mutationObserver.observe(node, { attributes: true });

        return mutationObserver;
    }
</script>

{#if !$started}
    <button style="display: none;" id="#start" on:click|preventDefault|stopPropagation={() => { start(); }}>Start</button>
{/if}

{#if open}
    <button transition:fade={{ duration: 100 }} on:click|preventDefault|stopPropagation={() => { document.getElementById("AeriesFullPageContent").click(); }} aria-label="Close Search" class="{$settings.mode == 'dark' ? 'bg-zinc-100 bg-opacity-25' : $settings.mode == 'light' ? 'bg-zinc-900 bg-opacity-25' : 'bg-zinc-900 dark:bg-zinc-100 bg-opacity-25 dark:bg-opacity-25 '} w-full h-full absolute z-10">

    </button>
{/if}

{#if current == "Gradebook"}
    <Periods started={started} {defaultKeywords} {settings}></Periods>
{:else if current == "Gradebook Details"}
    <Period started={started} {settings}></Period>
{:else if current == "Dashboard"}
    <Dashboard started={started} {settings}></Dashboard>
{/if}