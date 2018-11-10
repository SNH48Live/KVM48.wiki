Performance VODs (`-m perf`) typically come with garbage commercials in the beginning. To cut the crap out, here's my mpv plugin that backs up and cuts a video directly on *nix, and generates a batch script to do that on Windows (because the video file cannot be renamed while open in mpv on Windows).

Usage should be straightforward from the keybinding declarations at the end:

```lua
mp.add_key_binding("alt+s", "set_start_time", set_start_time)
mp.add_key_binding("alt+e", "set_end_time", set_end_time)
mp.add_key_binding("ctrl+alt+c", "cut_media", cut_media)
```

The plugin:

```lua
local msg = require "mp.msg"

start_time = -1
end_time = -1

function set_start_time()
    start_time = mp.get_property_number("time-pos", -1)
    mp.osd_message("start time: " .. start_time)
end

function set_end_time()
    end_time = mp.get_property_number("time-pos", -1)
    mp.osd_message("end time: " .. end_time)
end

function is_windows()
    return os.getenv("OS") == "Windows_NT"
end

function escape_arg(arg)
    if is_windows() then
        return '"' .. arg .. '"'
    else
        return "'" .. arg:gsub([[']], [['\'']]) .. "'"
    end
end

function escape_ffmpeg_option(val)
    return val:gsub([[\]], [[\\]]):gsub([[:]], [[\:]])
end

function split_ext(path)
    return path:match("(.*)(%.[A-Za-z0-9]+)")
end

function basename(path)
    local name = path:gsub("(.*\\)(.+)", "%2")
    return name
end

function to_ascii(filename)
    local ascii =
        string.gsub(
        filename,
        ".",
        function(c)
            local ord = c:byte()
            if ord >= 0x20 and ord <= 0x7E then
                return c
            else
                return string.format("%X", ord)
            end
        end
    )
    -- Limit to 200 characters
    return ascii:sub(0, 200)
end

function extend_array(a, b)
    for _, v in ipairs(b) do
        table.insert(a, v)
    end
end

function execute_with_env(cmd, env)
    local cmds = {}
    if is_windows() then
        for key, val in pairs(env) do
            table.insert(cmds, "set " .. escape_arg(key .. "=" .. val))
        end
        table.insert(cmds, cmd)
        compound_cmd = table.concat(cmds, " & ")
    else
        for key, val in pairs(env) do
            table.insert(cmds, "export " .. key .. "=" .. escape_arg(val))
        end
        table.insert(cmds, cmd)
    end
    local compound_cmd = table.concat(cmds, " && ")
    msg.info(compound_cmd)
    os.execute(compound_cmd)
end

function cut_media()
    if (start_time < 0 and end_time < 0) or (start_time >= end_time and end_time >= 0) then
        mp.osd_message("invalid start/end time")
        return
    end

    local path = mp.get_property("path")
    local log = path .. ".log"
    local bak = path .. ".bak"
    local src = bak
    local dst = path

    local args = {"ffmpeg", "-hide_banner", "-y"}
    if start_time > 0 then
        extend_array(args, {"-ss", start_time})
    end
    -- "file:"" ensures that FFmpeg does not try to interpret colons in
    -- filenames as protocol delimiters.
    extend_array(args, {"-i", "file:" .. escape_arg(src), "-c", "copy", "-movflags", "faststart"})
    if end_time > 0 then
        extend_array(args, {"-t", start_time > 0 and (end_time - start_time) or end_time})
    end
    extend_array(args, {"file:" .. escape_arg(dst)})
    local cmd = table.concat(args, " ")
    local env = {FFREPORT = "file=" .. escape_ffmpeg_option(log) .. ":level=32"}

    if is_windows() then
        -- Since we can't rename the currently open video, we write a batch file
        -- instead for the task.
        local batpath = path .. ".bat"
        local bat = io.open(batpath, "w")
        if not bat then
            msg.error("cannot open " .. batpath .. " for writing")
            ---- Failed attempt with winapi: I can't for the hell of me get mpv to load winapi.
            -- msg.warn("trying short path...")
            -- local status, winapi = pcall(require, "winapi")
            -- if not status then
            --     msg.error("winapi not found (luarocks install winapi)")
            --     return
            -- end
            -- local shortpath = winapi.short_path(batpath)
            -- bat = io.open(shortpath, "w")
            -- if not bat then
            --     msg.error("still cannot open " .. shortpath .. " for writing")
            --     msg.warn("check 8dot3name status (fsutil 8dot3name query <drive>)")
            --     msg.warn("also make sure non-ASCII parent directories have short names")
            -- end
            batpath = os.getenv("USERPROFILE") .. "\\Desktop\\" .. to_ascii(basename(path)) .. ".bat"
            bat = io.open(batpath, "w")
            if not bat then
                msg.error("also cannot open " .. batpath .. " for writing")
                return
            end
        end
        bat:write("chcp 65001\n")
        bat:write(table.concat({"ren", escape_arg(path), escape_arg(basename(bak))}, " ") .. "\n")
        bat:write(cmd .. "\n")
        -- bat:write("pause\n")
        bat:close()
        mp.osd_message("wrote " .. batpath)
        msg.warn("wrote " .. batpath)
    else
        if not os.rename(path, bak) then
            msg.error("failed to move original file to backup")
            return
        end
        execute_with_env(cmd, env)
    end
end

mp.add_key_binding("alt+s", "set_start_time", set_start_time)
mp.add_key_binding("alt+e", "set_end_time", set_end_time)
mp.add_key_binding("ctrl+alt+c", "cut_media", cut_media)
```