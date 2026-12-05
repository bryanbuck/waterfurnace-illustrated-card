# WaterFurnace Illustrated

An animated Home Assistant dashboard card for a WaterFurnace 5 Series geothermal installation. The cabinet shows the compressor and blower operating independently, with the main domestic hot water tank to its left, two duct zones to its right, and the ground loop below.

[Try the interactive demo](https://bryanbuck.github.io/waterfurnace-illustrated-card/demo.html) to switch between seven simulated operating conditions.

![WaterFurnace in stage 1 heating with the first floor calling, airflow to both floors, and the desuperheater circulator running.](docs/images/waterfurnace-heating.png)

This card is derived from [Heat Pump Flow Card by Xerolux](https://github.com/Xerolux/heatpump-flow-card), version 1.16.1 ([upstream commit](https://github.com/Xerolux/heatpump-flow-card/commit/2806dfee4e916ec8c20bb1ee90172616d33b4916)). Xerolux supplied the renderer, animated refrigerant circuit, tank, pump, pipe and zoom components. This adaptation adds the water-to-air layout, duct airflow, direct desuperheater plumbing and per-zone telemetry. Both projects use the [MIT license](LICENSE).

## Installation

In HACS, open Custom repositories, enter the URL of this GitHub repository and choose **Dashboard**. Download the card, refresh the browser, edit a dashboard, and choose **WaterFurnace Illustrated**. Select the equipment and thermostat entities in the visual editor. The minimum dashboard card configuration is:

```yaml
type: custom:waterfurnace-illustrated-card
```

For manual installation, copy `dist/waterfurnace-illustrated-card.js` into the `www` folder alongside your Home Assistant configuration file. Register `/local/waterfurnace-illustrated-card.js` as a JavaScript module in dashboard resources and refresh. When migrating from a manual v5 installation, replace the prior resource entry and retain the entity mappings on the existing card.

## Supported installation

The layout depicts one shared blower, a controlled first-floor damper, a mechanically open second-floor damper and a desuperheater feeding the main tank directly. Upstairs airflow follows the shared blower even if the upstairs thermostat is idle. This fixed-open assumption matters when using the card on another installation.

Download the repository and open `demo.html` locally to explore simulated operating modes. The sample configuration is in [examples/card.yaml](examples/card.yaml).

## Connect the readings

- Use actual equipment status for the system operating mode. The mode and compressor fields display the source values, including a compressor stage if available.
- The thermostat supplies current_temperature, temperature (or target_temp_low and target_temp_high), and hvac_action. If your zoning controller exposes a better demand signal, add a call field under lower or upper with its entity ID. A field may also reference an attribute, e.g. {entity: climate.downstairs, attribute: hvac_action}. Calls are displayed independently of damper position.
- Use running feedback for the blower and desuperheater circulator. For blower RPM, use a mapping such as {entity: sensor.blower_rpm, above: 0}. The selected loop flow rate animates circulation above zero. A separate loop_circulation entity overrides it when configured. Animated water lines indicate the mapped signal is active. The loop temperature difference uses leaving minus entering in the sensors' common unit.
- Select the optional Zone fan status for each floor. Use an operating status such as on/off, not a selected fan mode such as auto. The first-floor fan being on indicates the damper is likely open. An off or unavailable zone fan leaves its physical position unknown. Dedicated first-floor damper feedback takes priority. With no fan-status entity selected, the thermostat-call inference applies. The upstairs fan status is displayed independently of the fixed-open damper. Both duct animations require blower activity.
- lower_damper should represent the first-floor damper. Set lower_damper_source to command if the source reports the actuator command. If only the thermostat call is available, omit lower_damper. With neither damper nor zone-fan feedback and the blower running, an active heating/cooling demand (or a separate binary call that is on) shows Expected (call). An idle or unavailable call leaves airflow Unknown. The damper is labeled unmonitored throughout. The second-floor damper is fixed open by design.
- Boolean fields understand common pairs such as on/off, open/closed, and running/stopped. Override strings as needed, e.g. {entity: sensor.zone1_actuator, on_values: [energized], off_values: [released]}. Verify polarity on your controller. For numeric feedback, above compares the reading with a threshold. Unexpected values remain unknown.
- Expected airflow means the blower is running and the branch is open or commanded open. It is an inference. This schematic does not measure airflow volume. The card shows Off whenever the blower is confirmed off or the branch is confirmed closed. An unknown state uses a dotted route. A missing temperature displays a dash. The card sends no equipment commands.

## Reading the schematic

The WaterFurnace is in the center. Its upper compartment shows the supply blower and its lower cutaway shows the compressor and refrigerant circuit. The tank and its desuperheater pump are on the left. The second floor sits above the first floor on the right. Wide ducts carry moving air streaks. Narrow pipes carry moving dots. The underground drawing shows a schematic loop, with entering and leaving temperatures referenced to the heat pump.

## Compressor visualization

The heat pump panel uses the original rotating compressor and four-point refrigerant loop from Xerolux/heatpump-flow-card v1.16.1 (commit 2806dfee4e916ec8c20bb1ee90172616d33b4916). The geothermal layout runs inside that card’s renderer and uses its zoom, pipe animations and tank graphic. The fork registers its own card and editor names so it can be installed alongside the original.

Select the actual compressor status, stage, or load. Binary on/off, Stage 1 / Stage 2, and positive numeric stages or loads are supported. For a wattage sensor with a standby draw, configure an above threshold in YAML. For integration-specific state names, supply on_values and off_values. Missing or unrecognized compressor feedback pauses the animation. The equipment mode, thermostat demand, and blower have no effect on the compressor animation.

Select any available discharge, condenser, liquid-line, and suction temperature entities to populate the four numbered readouts. The circuit also works with compressor status alone. The example data in demo.html is simulated. Upstream license and copyright are in LICENSE.
