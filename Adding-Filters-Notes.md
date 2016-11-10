1. Used this class to create a searchable list:
https://silviomoreto.github.io/bootstrap-select/examples/#live-search_1
2. Tried to append option tags in js after the table rows are dynamically appended, but it wouldn't work with class="selectpicker".  Did work with class="pure-dropdown," but that's not searchable.
3. Tried refreshing .selectpicker after appending each option which sort of worked but slowed down the page too much:
``` $('.selectpicker').selectpicker('refresh'); ```

4. Tried to append the whole select tag at once but that didn't work either.

5. Consider: I've been using the current_data_rows array to populate the artist dropdown, but since it only pulls up to 1500 videos it will only show artist A-W or something like that.
