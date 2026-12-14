# Game Engines


 *Almost*[^g3d] all of the engines `bsp_tool` supports are descended from the [Quake Engine](Quake/index.md).

It's surprisingly difficult to find consistent names for the various game engines.
Definitions given here *will* conflict with other sources.


## Family Tree

<div class="svg-wrapper">
  <svg viewBox="0 0 512 192" xmlns="http://www.w3.org/2000/svg" xmlns:xhtml="http://www.w3.org/1999/xhtml">
    <path d="M 61 73 C 91 73, 86 41, 96 41"/><!-- Quake to Quake 2 -->
    <path d="M 61 73 C 91 73, 86 107, 96 107"/><!-- Quake to ReMakeQuake -->
    <path d="M 156 41 C 171 41, 166 9, 176 9"/><!-- Quake 2 to Id Tech 2 -->
    <path d="M 156 41 C 171 41, 166 73, 176 73"/><!-- Quake 2 to Source -->
    <!-- row 0 -->
    <foreignObject x="16" y="0" width="256" height="32">
      <a class="node engine-genesis3d" href="./Genesis3d/">Genesis3D</a>
    </foreignObject>
    <foreignObject x="176" y="0" width="256" height="32">
      <a class="node engine-id-tech2" href="./Id Tech 2/">Id Tech 2</a>
    </foreignObject>
    <!-- row 1 -->
    <path d="M 96 41 L 416 41"/>
    <foreignObject x="96" y="32" width="256" height="32">
      <a class="node engine-quake2" href="./Quake 2/">Quake 2</a>
    </foreignObject>
    <foreignObject x="176" y="32" width="256" height="32">
      <a class="node engine-id-tech3" href="./Id Tech 3/">Id Tech 3</a>
    </foreignObject>
    <foreignObject x="256" y="32" width="256" height="32">
      <a class="node engine-iw" href="./IW 1.0/">IW 1.0</a>
    </foreignObject>
    <foreignObject x="336" y="32" width="256" height="32">
      <a class="node engine-iw" href="./IW 2.0/">IW 2.0</a>
    </foreignObject>
    <foreignObject x="416" y="32" width="256" height="32">
      <a class="node engine-iw" href="./IW 3.0/">IW 3.0</a>
    </foreignObject>
    <!-- row 2 -->
    <path d="M 56 73 L 256 73"/>
    <foreignObject x="16" y="64" width="256" height="32">
      <a class="node engine-quake" href="./Quake/">Quake</a>
    </foreignObject>
    <foreignObject x="96" y="64" width="256" height="32">
      <a class="node engine-goldsrc" href="./GoldSrc/">GoldSrc</a>
    </foreignObject>
    <foreignObject x="176" y="64" width="256" height="32">
      <a class="node engine-source" href="./Source/">Source</a>
    </foreignObject>
    <foreignObject x="256" y="64" width="256" height="32">
      <a class="node engine-titanfall" href="./ReSource/">ReSource</a>
    </foreignObject>
    <!-- row 3 -->
    <foreignObject x="96" y="96" width="256" height="32">
      <a class="node engine-rmq" href="./ReMakeQuake/">ReMakeQuake</a>
    </foreignObject>
  </svg>
</div>


[^g3d]: the one exception being Genesis3D
