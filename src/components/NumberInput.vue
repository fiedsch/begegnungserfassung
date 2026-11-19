<template>
    <input
            class="form-control number-input" :class="{'valid':isValid, 'invalid':!isValid}"
            :name="inputname"
            :placeholder="placeholder"
            autocomplete="off"
            @change="update"
            :value="value"
            @focus="onFocus"
            @blur="onBlur"
            data-turbo="false"
    >
</template>

<script>
export default {
    name: 'NumberInput',
    props: {
        inputname: {
            type: String,
            required: true
        },
        placeholder: {
            type: String,
            default: ""
        }
    },
    computed: {
        value() {
            return this.$store.state.highlights[this.inputname]
        },
        isValid() {
            let value = this.$store.state.highlights[this.inputname]
            return undefined === value || String(value).match(/^\d*$/)
        }
    },
    methods: {
        update(event) {
            this.$store.dispatch('setHighlight', { key: event.target.name, value: event.target.value })
        },
        onFocus(e) {
            let id = e.target.name.replace(/^(.+_)/, '')
            //console.log('focus NumberInput '+e.target.name)
            this.$emit('focus', id)
        },
        onBlur(e) {
            let id = e.target.name.replace(/^(.+_)/, '')
            //console.log('blur NumberInput '+e.target.name)
            this.$emit('blur', id)
        }
    },
    watch: {
        inputname(newName, oldName) {
            this.$store.dispatch('setHighlight', { key: newName, value: this.$store.state.highlights[oldName] })
            this.$store.dispatch('setHighlight', { key: oldName, value: '' })
        }
    },
    beforeDestroy() {
        this.$store.dispatch('setHighlight', { key: this.inputname, value: '' })
    }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style>
    input[type=number].number-input::-webkit-inner-spin-button,
    input[type=number].number-input::-webkit-outer-spin-button {
        -webkit-appearance: none;
        margin: 0;
    }
    input[type=number] {
        -moz-appearance:textfield;
        width: inherit;
    }
.number-input.valid { }
.number-input.invalid {
    background-color: orangered;
    color: white;
}
</style>
