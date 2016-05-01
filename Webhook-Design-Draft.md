I'll edit this up to be an actual wiki page instead of just a copy-pasted file later, but here's what I'm thinking for the Webhooks API.
```python
# Just as a meta note, this file is following Python syntax rules, not strict
# JSON rules. The webhook API will be using JSON, it's just a bit easier for me
# to write this document like this.

event_types = {
    # These event types will be able to be registered on a division as well as
    # by an individual user on their own requests.
    'request_submit': ('Fired when a Request is submitted to a Division.'
                       'Note that this will be fired multiple times if a '
                       'Request is moved to a new Division. This is an attempt'
                       ' to ease the eventual transition when I work on '
                       'separating Killmail info from Requests (see Github '
                       'issue #46 for details).'),
    'action_add': ('Fired when an Action is added to a Request. Actions are'
                   ' things that change a Request\'s status, in addition to'
                   ' comments.'),
    'status_change': ('Convenience event for when an API consumer doesn\'t '
                      'need all of the information of the `action` event. This'
                      'event type does not fire when a comment is added to a'
                      ' Request.'),
    'comment_add': ('Counterpart to the `status` event type. Will only fire '
                    'when a comment is added to a Request.'),
    'payout_change': 'Fired when the base payout of a Request is changed.',
    'modifier_change': ('Fired when a modifier is added to a Request or '
                        'voided.'),
    # These event types will be able to to registered on an entire app
    # instance, and will need to be configured by a site-wide admin
    'note_add': 'Fired when a Note is added to a User.',
    'role_change': ('Fired when a Permission is added to or removed to from a'
                    ' Division.'),
    'login': 'Fired when a User logs in.',
    'division_add': 'Fired when a Division is created.',
}


request_submit_hook = {
    # All hook payloads will have an 'event' data member with one of the event
    # types listed above.
    'event': 'request_submit',
    # As mentioned above, this API is a half-step towards separating a Killmail
    # data from Request data. This means there will be some differences from
    # the existing read-only API.
    'killmail': {
        'href': 'https://zkillboard.com/kill/39861569/', # The link to the
                                                         # killmail submitted.
        'pilot': {
            'id': 570140137,
            'name': 'Paxswill',
            'corporation': {
                'id': 1018389948,
                'name': 'Dreddit',
            },
            # For those Pilots without an alliance, this item will be null.
            'alliance': {
                'id': 498125261,
                'name': 'Test Alliance Please Ignore',
            },
        },
        'timestamp': '2014-07-02T19:26:00' # This is equivalent to the kill
                                           # timestamp in the old API.
        'location': {
            'system': {
                'id': 30001160,
                'name': 'WD-VTV',
            },
            'constellation': {
                'id': 20000169,
                'name': 'UX3-N2'
            },
            'region': {
                'id': 10000014
                'name': 'Catch',
            },
        },
        'ship': 'Guardian',
    },
    'id': 39861569, # This ID will maintain the same semantics of the current
                    # request ID, in that it is also the ID of the killmail.
    'href': 'http://example.com/requests/12345', # An absolute URL to this
                                                 # request in the app.
    'division': { # The division this hook is being fired for.
        'id': 1,
        'name': 'Example Division',
    },
    'timestamp': '2014-07-09T19:43:58.126158', # This is equivalent to the
                                               # submission timestamp in the
                                               # old API
    'user': {
        'id': 42,
        'name': 'paxswill',
        'notes': [
            # If a user has no notes about them, this array will be empty.
            {
                'id': 34
                'note': 'A note about the user.',
                'timestamp': '2016-04-30T21:17:35',
                'submitter': { # The person who made the note
                    'id': 42,
                    'name': 'paxswill',
                },
            },
        ],
    },
    'details': 'Some text here.',
}

# The consumer MAY respond to a request. Not sure how I'm going to do this (a
# new HTTP request? Response to the original request?).
request_submit_response = {
    # All of these members are optional.
    'payout': 20000000, # Sets the base payout for the request
    'actions': [ # These actions are added in order.
        {
            'type': 'comment', # Required. One of 'approved', 'rejected',
                               # 'incomplete', 'evaluating',
                               # 'comment', or 'paid'. This must be a valid
                               # status for the request to move to (see
                               # documentation for the state diagram).
            'note': '', # Optional. If omitted, the default value is the empty
            # string.
        },
    ],
    'modifiers': [ # Order is irrelevant for modifiers, but they will probably
        # be added in order (this is an implementation detail, and
        # not guaranteed!).
        {
            'type': 'absolute', # Required. One of 'absolute' or 'relative'.
            'value': '5000000', # Required. If type is 'absolute', the amount
                                # to add to the base payout. For penalties, use
                                # a negative value. This value MAY be a String
                                # or a Number. String is recommended for
                                # absolute modifiers, as the app
                                # converts this value to a fixed point number.
            'note': '', # Optional. If omitted, the default value is the empty
            # string.
        },
    ],
}

action_add_hook = {
    'event': 'action_add',
    'action': { # The action that triggered this hook
        'user': {
            'id': 42,
            'name': 'paxswill',
        },
        'type': 'comment',
        'note': '', # May be empty, may have text.
                    # NOTE: should this be nullable?
        'timestamp': '2015-07-02T19:47:00'
    },
    'request': { 
        'killmail': {
            'href': 'https://zkillboard.com/kill/39861569/',
            'pilot': {
                'id': 570140137,
                'name': 'Paxswill',
                'corporation': {
                    'id': 1018389948,
                    'name': 'Dreddit',
                },
                'alliance': {
                    'id': 498125261,
                    'name': 'Test Alliance Please Ignore',
                },
            },
            'timestamp': '2014-07-02T19:26:00',
            'location': {
                'system': {
                    'id': 30001160,
                    'name': 'WD-VTV',
                },
                'constellation': {
                    'id': 20000169,
                    'name': 'UX3-N2'
                },
                'region': {
                    'id': 10000014
                    'name': 'Catch',
                },
            },
            'ship': 'Guardian',
        },
        'id': 39861569,
        'href': 'http://example.com/requests/12345',
        'division': {
            'id': 1,
            'name': 'Example Division',
        },
        'timestamp': '2014-07-09T19:43:58.126158',
        'user': {
            'id': 42,
            'name': 'paxswill',
            'notes': [
                {
                    'note': 'A note about the user.',
                    'timestamp': '2016-04-30T21:17:35',
                    'submitter': {
                        'id': 42,
                        'name': 'paxswill',
                    },
                },
            ],
        },
        'details': 'Some text here.',
        'actions': [
            # The action that triggered this hook /will/ be present in the
            # actions array. It /might not/ be the first (most recent) item in
            # the array.
            {
                'user': {
                    'id': 42,
                    'name': 'paxswill',
                },
                'type': 'comment',
                'note': '', # May be empty, may have text.
                # NOTE: should this be nullable?
                'timestamp': '2015-07-02T19:47:00'
                'id': 230,
            }
        ],
        'modifiers': [
            {
                'type': 'absolute', # One of 'absolute' or 'relative'.
                'value': '-5000000', # Absolute modifiers are given as strings
                                     # to avoid floating point errors.
                                     # Penalties have negative values (leading
                                     # negative sign), bonuses are positive (no
                                     # leading sign).
                'note': '',
                'timestamp':'2015-07-02T19:47:00',
                'id': 543, # The ID number of the modifier.
                'void': null, # If a modifier has not been voided (ie: it is
                              # still active), this member will be null.
            },
            {
                'type': 'relative',
                'value': 0.1, # Relative modifiers are given as double
                              # precision floating point numbers representing a
                              # percentage bonus or penalty (using the same
                              # logic as absolute modifiers: positive is bonus,
                              # negative is penalty).
                'note': 'Happy little bonus',
                'timestamp': '2010-12-24T12:24:10',
                'id': 9001,
                # If the modifier has been voided, instead of None, the value
                # will be similar to this:
                'void': {
                    'timestamp': '2014-07-02T19:26:00', # When the modifier was
                                                        # voided.
                    'user': { # The user that voided this modifier
                        'id': 42,
                        'name': 'paxswill',
                    },
                },
            },
        }

        ],
        'base_payout': '42000000',
        'payout': '37000000',
    },
}


# If a consumer's response includes an 'actions' member, that consumer will
# *not* recieve an event notification for those action(s) when they are added.
action_add_response = request_submit_response


status_change_hook = {
    'event': 'status_change',
    'href': 'http://example.com/requests/123456789',
    'old_status': 'evaluating',
    'new_status': 'approved',
    'note': '', # Like the action.note item above, might be nullable.
    'timestamp': '2015-07-02T19:47:00'
    'id': 765, # The ID of the Action that changed the status.
    'user': {
        'id': 42,
        'name': 'paxswill',
    },
}


comment_add_hook = {
    'event': 'comment_add',
    'href': 'http://example.com/requests/123456789',
    'note': 'Hopefully there\'s text here', # being a comment and all...
    'timestamp': '2015-07-02T19:47:00',
    'id': 325, # The ID of the Action, if you need to look it up later.
    'user': {
        'id': 42,
        'name': 'paxswill',
    },
}


# The convenience hooks will not be able to respond. If a consumer wants to do
# that, they'll have to use the action_add hook. Do note that read-only access
# will be available (somehow) to consumers via the link in the href member.
status_change_response = None
comment_add_response = None


payout_change_hook = {
    'event': 'payout_change',
    # Note, that even though the base and computed payouts are included for
    # both the old and new values, this hook is only fired when the base payout
    # changes. For when the computed payout changes, look at the
    # modifier_change event.
    'old_payout': {
        'base_payout': '42000000', # Again, note that this API will be emitting
                                   # the payout values and absolute modifiers
                                   # as strings to avoid running into floating
                                   # point issues.
        'payout': '37000000',
    },
    'new_payout': {
        'base_payout': '40000000',
        'payout': '35000000',
    }
    'user': {
        # While right now the user that changed a payout is not surfaced in the
        # app (nor is it recorded) this might change in the future.
        'id': 42,
        'name': 'paxswill',
    },
    'request': action_add_hook['request'],
}

# If a consumer's response includes a 'payout' member, that consumer will *not*
# recieve an event for that payout change.
payout_change_response = request_submit_response


modifier_change_hook = {
    'event': 'modifier_change',
    'modifier': { # The modifier that has been added or voided
        # For details on these fields, see action_add_hook.request.modifiers
        'type': 'relative',
        'value': -0.5, # Relative modifiers are specified as a percentage in
                         # a double precision floating point number.
        'note': '', # Again, might be null, might be an empty string. Not sure
                    # yet.
        'timestamp': '2014-07-02T19:26:00', # When the modifier was added.
        'id': 235, # This ID is global across the app, not by request.
        'void': None,
        # If the modifier has been voided, instead of None, the value will be
        # similar to this:
        'void': {
            'timestamp': '2014-07-02T19:26:00', # When the modifier was voided.
            'user': { # The user that voided this modifier
                'id': 42,
                'name': 'paxswill',
            },
        }
    },
    'user': {
        'id': 42,
        'name': 'paxswill',
    }
    'request': action_add_hook['request'],
}


# If a consumer's response includes a 'modifiers' member, that consumer will
# *not* recieve an event for that payout change.
modifier_change_response = request_submit_response


role_change_hook = {
    'event': 'role_change',
    'role': {
        'entity': { # The User or Group that that is being added/removed
            'type': 'group', # Will be either 'user' or 'group'
            'name': 'Test Alliance', # The name of the User or Group
            'id': 21,
            # Also note, the number of members in a Group will not be exposed
            # via this API.
        },
        'permission': 'submit', # Will be one of 'submit', 'review', 'pay',
                                # 'audit' or 'admin'.
    },
    'action': 'add', # Will be one of 'add' or 'remove'
    'user': { # The user who added or removed the role in question. Like the
              # payout_change event, this data is not logged within the app.
        'id': 42,
        'name': 'paxswill',
    },
    # No timestamp, as role changes are not logged within the app. If the
    # consumer needs that sort of record keeping, they will need to do it
    # themselves (which is why this hook is here).
}


# This might change in the future, but for now there are no valid responses.
role_change_response = None


note_add_hook = {
    'event': 'note_add',
    'note': ('The text of the note. If there are embedded links, they will not'
             ' be marked up in any way. This includes the automatic '
             'linkification of things in the form #1234567 that normally links'
             ' to the request of that number.'),
    'id': 39, # The note's ID number
    'timestamp':'2016-05-30T21:17:35' 
    'submitter': { # The person who's adding the note.
        'id': 42,
        'name': 'paxswill',
    },
    'user': { # The user the note is being added to.
        'id': 42,
        'name': 'Paxswill',
        'notes': [
            {
                'id': 34
                'note': 'A note about the user.',
                'timestamp': '2016-04-30T21:17:35',
                'submitter': {
                    'id': 40,
                    'name': 'Kalrogin Kerona',
                },
            },
            # The information about the newly added note will be duplicated in
            # this array.
            {
                'id': 39,
                'note': 'The same text as the top-level note member',
                'timestamp': '2016-05-30T21:17:35',
                'submitter': {
                    'id': 42,
                    'name': 'paxswill',
                },
            },
        ],
    },
}


# No response valid for the note_add hook.
note_add_response = None


#####
#####
##### The hooks and responses below here are not even close to being an actual
##### plan. I'm still thinking about them, but would be interested in your
##### thoughts on them.
#####
#####

# The intent of this hook is to allow for customized logging setups.
login_hook = {
    'event': 'login',
    'user': {
        'id': 42,
        'name': 'paxswill',
        'method': 'Test OAuth', # Note: this will probably be the only place
                                # the authentication method the user uses is
                                # mentioned in the API. For other resources, I
                                # do not think it's relevant information.
        'new': false, # Wether this is the first time the user has logged in.
    },
    'source_ip': '123.45.67.89', # The IP address (v4 or v6) the user signs in
                                 # from. Not sure if I'll keep this data in or
                                 # not.
}


# This will be a special API, probably enabled by a special app configuration
# option. Even then, this is still up in the air.
login_response = {
    'divisions': [ # Optional. Divisions to create.
        {
            'name': 'Clever Division Name',
            'roles': [
                {
                    'entity': 14, # The ID of a User or Group to grant this
                                  # permission to.
                    'permission': 'submit', # Must be one of 'submit',
                                            # 'review', 'pay', 'audit' or
                                            # 'admin'.
                },
            ],
        },
    ],
    'roles': [ # Optional. Roles to grant in existing divisions.
        {
            'division': 1, # The ID of a division to grant this permission in.
            'entity': 14, # The ID of a User or Group to grant this
                          # permission to.
            'permission': 'submit', # Must be one of 'submit',
                                    # 'review', 'pay', 'audit' or
                                    # 'admin'.
        },

    ],
}


division_add_hook = {
    'event': 'division_add',
    'id': 2,
    'name': 'A Second Division',
    'user': { # This user will be a site-wide admin.
        'id': 42,
        'name': 'paxswill',
    },
}


division_add_response = {
    'roles': [ # Optional. If present, must be an array.
        {
            'permission': 'submit', # Must be one of 'submit', 'review', 'pay',
                                    # 'audit' or 'admin'
            'entity': 40, # Must be the ID of a User or Group.
        },
    ],
}

```