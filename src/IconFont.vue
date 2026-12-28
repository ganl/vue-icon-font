<template>
  <svg v-if="useSvg" class="icon" :style="iconSize" aria-hidden="true">
    <use :xlink:href="iconname"></use>
  </svg>
  <i v-else class="iconfont" :class="iconname"></i>
</template>

<script>
export default {
  name: 'icon',
  props: {
    width: [Number, String],
    height: [Number, String],
    type: {
      type: String,
      default: 'svg'
    },
    name: {
      type: String,
      default: '',
      required: true
    }
  },
  data () {
    return {
      msg: 'Invalid icon'
    }
  },
  computed: {
    iconSize() {
      const size = value => typeof value === 'number' ? `${value}px` : value
      return { width: size(this.width), height: size(this.height) }
    },
    iconname() {
      let hash = this.type === 'svg' ? '#' : ''
      console.log(hash)
      return `${hash}icon-${this.name}`
    },
    useSvg() {
      let type = this.type
      return type === 'svg'
    }
  }
}
</script>

<style>
  .icon {
    width: 1em; height: 1em;
    vertical-align: -0.15em;
    fill: currentColor;
    overflow: hidden;
  }
</style>
