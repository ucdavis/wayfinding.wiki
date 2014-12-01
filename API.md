    $('#myMaps').wayfinding({
      'maps': [
        {'path': 'demo_map_1.svg', 'id': 'floor1'},
        {'path': 'demo_map_2.svg', 'id': 'floor2'}
      ],
      'path': {
        width: 3,
        color: 'cyan',
        radius: 8,
        speed: 8
      },
      'startpoint': function() {
        return 'lcd.1';
      },
      'defaultMap': 'floor1'
    });