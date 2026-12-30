# Butterfly A05 • 2.4 GHz ExpressLRS receiver

Open Butterfly.kicad_pro in KiCad 10. The native schematic and PCB are linked. Keep the local symbol library, footprint library, library tables and F1.wrl together with the project. Schematic.pdf is the printable drawing. See Checks/ for the electrical, layout and schematic parity reports. All 137 pin assignments, including 12 intentionally unused pins, match Connections.csv.

## Physical interface

The module is 11.00 mm wide × 19.44 mm long, 0.60 mm nominal thickness, two copper layers. All 31 placed parts, six pogo contacts and the I-PEX socket are on top. Nominal area before holes is 201.68 mm². See Checks/Export.txt for the mass calculation. Total flying weight needs measurement.

View the component side with J2 at upper right. The four J3 plated through-holes sit 2.54 mm above the four matching J1 castellations. Both rows have 2.54 mm pitch and connect pin for pin. Use either interface with a single power source. From left to right, connect ground, regulated 3.3 V, host RX and host TX. Use 3.3 V non-inverted full-duplex CRSF. The host landing pattern in Host/ is for hand soldering with no paste. Its origin is at J1 pin 1. Confirm clearances and the pad order on your Butterfly before ordering. Keep host copper covered under the module and keep the antenna end clear of conductive structure. Support the board against vibration.

## Fabrication and assembly

- Order a prototype with plated castellations. Four 0.80 mm plated holes with 1.40 mm copper lands are centered on the lower outline. Route through their centers after plating. Leave all four 1.00 mm J3 holes intact. For direct mounting, leave J3 empty and insulate the host surface under those four rings. J3 is intended for wire connections. Check clearance to nearby passives if fitting a header. The 0.20 mm drill tool is for vias only.
- Confirm 0.60 mm FR-4, two layers, 35 µm finished copper per side, 0.10 mm minimum trace and clearance, 0.40/0.20 mm vias and 0.10 mm annular rings with the fabricator. Request planar filled and copper-capped vias under both QFN exposed pads to prevent solder loss. Tent remaining vias. The Gerbers alone do not specify these processes. ENIG is preferred for pogo contacts.
- Use a panel for assembly as required by the factory. A05 uses 0201 imperial passives (0.6 × 0.3 mm), not the earlier 0402 layout. Review stencil apertures, orientation and feeder rotations with the assembler. U1 pin 1 is at lower left, U2 pin 1 at upper left. F1 red mark faces U2. Y1 uses FW520WFMT1, not the larger FL package. Both crystals use signal pads 1 and 3. Verify footprints against the ordered revisions.
- The common coordinate origin for CAM, test pads and placement is the lower left, positive Y upward. Both J1 and J3 have exposed annular rings on the back. The underside includes signal tracks as well as ground fill. Keep it insulated.
- J2 is the I-PEX MHF I three-pad 20279-001E-03. The 3D preview uses a similar U.FL socket for visualization only. Fit the part from the BOM. The connector-specific shared solder-mask opening follows the I-PEX land pattern. KiCad permits shared mask on J2 only. Keep the center free of top copper and solder mask. See the drawing on page 7 linked below.
- Use a 50 ohm 2.4 GHz antenna with a matching MHF I plug. Snap the plug on vertically with the board supported. Route the coax out to the right and add strain relief. Allow for the chosen cable and plug beyond the bare board outline. Verify full clearance in the airframe. Attach the antenna before powering the radio. RF matching and range still require testing.

## Flashing and bring-up

1. Check resistance between 3.3 V and ground and inspect QFN joints. Use a current-limited regulated 3.3 V supply with about 600 mA available for transients. No external LDO or 5 V input protection is fitted. Use one power source. Do not feed the host and a second supply into TP4 at once.
2. Use a 3.3 V UART adapter and the six 0.80 mm contact pads on 1.27 mm centers. Start at the white G. See Assembly/Programming.csv. Flash before mounting or isolate the host TX. Connect common ground, adapter RX to TP5 and adapter TX to TP6.
3. Hold TP1 low. Pull TP2 low briefly, release TP2 and then release TP1. Flash the ExpressLRS Generic ESP8285 2.4GHz RX target via UART with hardware DC-DC disabled. Use the same ELRS major version and binding phrase as the transmitter. Pulse TP2 low again with TP1 open to boot normally.
4. Use wired updates. Disable automatic Wi-Fi entry if available. The ESP Wi-Fi port has a provisional dummy load and no antenna. J2 serves the SX1280. No LED is fitted. Verify boot and CRSF operation via UART.
5. Scope the supply during startup and telemetry. Check both clock frequencies, RF output and sensitivity, then test range, telemetry and failsafe with propulsion disabled before flight. DRC verifies layout constraints only. RF performance, host fit, production yield and finished weight remain untested.

## References

- [ESP8285 datasheet](https://documentation.espressif.com/0a-esp8285_datasheet_en.pdf)
- [SX1280 data sheet and land pattern](https://www.tme.eu/Document/1042f35a88b6ee421559d19923804032/SX128x.pdf)
- [Johanson RF filter drawing](https://www.johansontechnology.com/datasheets/2450FM07D0034/2450FM07D0034.pdf)
- [ELRS Generic 2400 target](https://github.com/ExpressLRS/targets/blob/master/RX/Generic%202400.json)
- [ELRS Nano reference](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_Nano)

- [I-PEX MHF I manufacturer drawing, page 7](https://www.i-pex.com/sites/default/files/downloads/pdf/CATALOG_MHF_I_4pads_Receptacle_E.pdf#page=7)
