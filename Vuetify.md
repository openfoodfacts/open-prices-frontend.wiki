https://vuetifyjs.com/en/

## Responsiveness

```
<span v-if="$vuetify.display.smAndUp">Looooong Text</span>
<span v-else>Short</span>
```

```
if (!this.$vuetify.display.smAndUp) return 5
return 25
```

```
<span class="d-sm-none">Short</span>
<span class="d-none d-sm-inline-flex">Looooong Text</span>
```