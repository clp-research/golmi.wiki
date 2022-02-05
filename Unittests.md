To run all tests:
```bash
python -m unittest
```

To test only parts:
```bash
python -m unittest -k test_config
python -m unittest -k test_flask_endpoints
python -m unittest -k test_grid
python -m unittest -k test_model
python -m unittest -k test_object
python -m unittest -k test_pentomino
python -m unittest -k test_socketio
```
(etc.)