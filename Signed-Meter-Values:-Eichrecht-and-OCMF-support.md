SteVe supports signed meter values in the [OCMF](https://github.com/SAFE-eV/OCMF-Open-Charge-Metering-Format) format, as described in the OCA application note [Signed Meter Values in OCPP](https://openchargealliance.org/wp-content/uploads/2025/05/signed_meter_values-v10-1.pdf).
The values can be sent as plain OCMF or wrapped in the `SignedMeterValue` JSON, base64-encoded or not.

For each transaction, SteVe:
* shows the signed begin and end values in the transaction details page,
* runs basic checks (e.g. whether the signatures are valid and the signed values match the transaction),
* exports the signed values as XML for the [S.A.F.E. transparency software](https://github.com/SAFE-eV/transparenzsoftware).

The public key of the meter is taken from the signed meter value, or from the `MeterPublicKey[connectorId]` configuration key of the charge point.

The checks in SteVe are not a full verification. To verify a transaction (e.g. for the customer), open its XML file with the S.A.F.E. transparency software.
The signed meter data and the XML file are also available in the REST API (`/api/v1/transactions/{transactionPk}?withSignedMeterData=true` and `/api/v1/transactions/{transactionPk}/safe.xml`).