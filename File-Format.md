Map files can be created via any SVG tool.

## Structure

Within the SVG file there should be group elements for `Rooms`, `Portals`, `Doors`, and `Paths` under the root element. There can be other elements to hold the graphical representation of the map. 

### Rooms

The Rooms group should consist of `<a>` elements that identify the room and make it clickable.

    <g id="Rooms">
      <a id="lobby_1_" xlink:href="#" >
        <g>
          <rect x="279.5" y="399.5" fill="#E6E6E6" width="44" height="26"/>
          <path d="M323,400v25h-43v-25H323 M324,399h-45v27h45V399L324,399z"/>
        </g>
      </a>

### Portals

Portals do not display on the map, but provide a point at which maps can be joined so that travel from one map can continue onto another map.

    <g id="Portals">
      <line id="Elev.1.floor2" fill="none" stroke="#FF00FF" x1="297" y1="237" x2="315" y2="255"/>
      <line id="Stair.1.floor2" fill="none" stroke="#FF00FF" x1="297" y1="273" x2="288" y2="273"/>
    </g>

In this instance we see two portals `Elev.1.floor2` and `Stair.1.floor2`. The naming is to determine the portal type `Elev`, `Stair`, or `Door` where elevators and doors are presumed to be accessible and stairs are not. The next element is the identifier for a particular portal. If there are two stairwells in a building all of the stairs in a stairwell would share a common identifier. The last element is the name of the map to look for the connecting portal on. For instance `Elev.1.floor2` on the first floor map would connect to `Elev.1.floor1` on the second floor map.

### Doors

Doors identify travel origins and destinations. Every Room element should have at least one door element.

    <g id="Doors">
      <line id="lobby" fill="none" stroke="#00FF00" x1="297" y1="408" x2="306" y2="417"/>
      <line id="R121_1_" fill="none" stroke="#00FF00" x1="117" y1="156" x2="126" y2="165"/>

The identifier for a door line element is used to target it for routing.

### Paths

Paths connect to other paths, doors and portals. The endpoints must have exactly matching x and y values.

    <g id="Paths">
      <line fill="none" stroke="#00FFFF" x1="297" y1="273" x2="315" y2="273"/>
      <line fill="none" stroke="#00FFFF" x1="342" y1="264" x2="342" y2="336"/>

