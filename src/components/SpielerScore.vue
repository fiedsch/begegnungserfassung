<template>
    <input
            class="form-control spieler-score"
            :name="inputname" v-model.number="score"
            type="number"
            min="0" max="3"
            autocomplete="off"
            title="Spieler Score"
            @keyup="focusNextInput"
            data-turbo="false"
    >
</template>

<script>
/**
 *
 */

    export default {
    name: 'SpielerScore',
    props: {
        team: {
            type: Object,
            required: true
        },
        index: {
            type: Number,
            required: true
        },
        automove: {
            type: Boolean,
            default: false
        }
    },
    methods: {
        // when entering a digit (we assume scores to be <= 3 -- see the template where we have max="3") jump to the next input field
        focusNextInput(e) {
            if (!this.automove) { return }
            if (e.code.match(/^Digit/)) {
                const inputs = Array.from(document.querySelectorAll('input[class*="spieler-score"]'))
                const index = inputs.indexOf(e.target);
                if (index < inputs.length - 1) {
                    inputs[index + 1].focus();
                }
            }
        }
    },
    computed: {
        spielplan() {
            return this.$store.state.spielplan
        },
        inputname: {
            get: function () {
                return 'score_' + this.team.key + '_' + this.index
            }
        },
        score: {
            get: function () {
                return this.spielplan[this.index].scores[this.team.key]
            },
            set: function (newValue) {
                let result = null, current = this.spielplan[this.index];
                current.scores[this.team.key] = newValue === '' ? null : newValue;
                // Wenn beide Ergebnisse vorliegen gibt es das Gesamtergebnis (Seiteneffekt: result setzen)
                if (current.scores['home'] != null && current.scores['away'] != null) {
                    if (current.scores['home'] === current.scores['away']) {
                        result = '1:1'
                    } else if (current.scores['home'] < current.scores['away']) {
                        result = '0:1'
                    } else if (current.scores['home'] > current.scores['away']) {
                        result = '1:0'
                    }
                }
                current.result = result;
                // .splice to trigger Vue's view updates,
                // see https://vuejs.org/v2/guide/list.html#Caveats
                // FIXME: use .set()
                this.spielplan.splice(this.index, 1, current);
            }
        }
    }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style>
    input[type=number].spieler-score::-webkit-inner-spin-button,
    input[type=number].spieler-score::-webkit-outer-spin-button {
        -webkit-appearance: none;
        margin: 0;
    }
    input[type=number] {
        -moz-appearance:textfield;
        width: 2em;
    }
</style>
