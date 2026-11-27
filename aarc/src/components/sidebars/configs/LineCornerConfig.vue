<script setup lang="ts">
import ConfigSection from './shared/ConfigSection.vue';
import { storeToRefs } from 'pinia';
import { useConfigStore } from '@/models/stores/configStore';
import { useEnvStore } from '@/models/stores/envStore';
import { clamp } from '@/utils/lang/clamp';

const envStore = useEnvStore()
const { config } = storeToRefs(useConfigStore())

function apply(value?: string){
    const n = value ? parseFloat(value) : NaN
    if(!isNaN(n))
        config.value.lineTurnAreaRadius = clamp(n, 0, 200)
    envStore.rerender([], undefined)
}
</script>

<template>
<ConfigSection :title="'圆角半径'">
    <table class="fullWidth">
        <tbody>
        <tr>
            <td>全局圆角</td>
            <td>
                <input :value="config.lineTurnAreaRadius"
                    @blur="e=>apply((e.target as HTMLInputElement).value)"/>
            </td>
        </tr>
        <tr>
            <td class="explain" colspan="2">
                线路转角的基准圆角半径；<br/>
                单条线路可在“线路属性-圆角”中覆盖(设为0用此全局值)
            </td>
        </tr>
        </tbody>
    </table>
</ConfigSection>
</template>
