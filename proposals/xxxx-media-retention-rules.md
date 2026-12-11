# MSCxxxx: Media retention rules

Managing media on a homeserver is one of the more difficult tasks when it comes to server
administration, as there currently exists no way to know whether an MXC points to an image sent four
years ago and never seen again, or a sticker pack that sees frequent use.

To help resolve this, there have been a few MSCs suggested already, namely [MSC3911] and [MSC4396].
These two solve the above problem in a similar way, which is to link every MXC to a specific event.
This comes with two major downsides:
1. They assume all uploaded media is linked to an event.
2. They deprecate existing endpoints in favor of new ones with different formats and API responses,
   requiring a lot of changes to implement.

This MSC proposes a different solution: Admin-configurable retention rules. This will allow
administrators to set user-selectable policies for how long they want their own media to be retained
for.


## Proposal

- Different defaults for different types of media (sticker, emoji, pfp, banner, meta (sso login or other logos))
- Drop-down for client side
- New endpoint for fetching retention config
- Client-specific UI for selecting retention, new query param for media create endpoints, fefault to
  storing forever if missing (backwards-compatible)
- 


## Potential issues

- What to do in case an admin deletes a retention rule which is already in use
- Every user selecting "infinite" (only permit "infinite" for specific event types? can only be mitigated client-side)


## Alternatives

[MSC3911] or [MSC4396]

Basing on last view time instead of upload time?

TODO

## Security considerations

- Really low retention periods can make 
- Other servers are not required to delete media when it expires

TODO

## Unstable prefix

*If a proposal is implemented before it is included in the spec, then implementers must ensure that the
implementation is compatible with the final version that lands in the spec. This generally means that
experimental implementations should use `/unstable` endpoints, and use vendor prefixes where necessary.
For more information, see https://spec.matrix.org/proposals/#early-release-of-an-mscidea. This section
should be used to document things such as what endpoints and names are being used while the feature is
in development, the name of the unstable feature flag to use to detect support for the feature, or what
migration steps are needed to switch to newer versions of the proposal.*

TODO


## Dependencies

None.
