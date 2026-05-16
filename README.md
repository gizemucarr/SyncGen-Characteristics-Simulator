# SyncGen-Characteristics-Simulator
A MATLAB-based interactive GUI for simulating and analyzing synchronous generator characteristics (OCC, SCC, and Air-Gap lines) with real-time parameter interpolation.
% --- MATLAB SYNCHRONOUS GENERATOR DYNAMIC CURVE SIMULATOR ---

function generator_advanced_gui()
    % Close any existing figures
    close all; 
    
    % Main Figure Window
    fig = figure('Name', 'Synchronous Generator Characteristic Simulator', ...
        'Position', [100, 80, 1150, 720], ...
        'MenuBar', 'none', ...
        'NumberTitle', 'off', ...
        'Resize', 'off');
    movegui(fig, 'center');
    
    % --- TABLE DATA (Reference points for interpolation) ---
    If_vec  = [320, 365, 380, 475, 570];
    Voc_vec = [13.0, 13.8, 14.1, 15.2, 16.0];
    Vag_vec = [15.4, 17.5, 18.3, 22.8, 27.4];
    Isc_vec = [1040, 1190, 1240, 1550, 1885];
    
    % Control flag to prevent infinite slider loops
    isUpdating = false;
    
    % ================= UI LAYOUT DESIGN =================
    
    % 1. CONSTANT PARAMETERS PANEL (Top Left)
    uicontrol('Style', 'text', 'String', 'CONSTANT PARAMETERS:', 'Position', [20, 675, 450, 25], ...
        'FontSize', 11, 'FontWeight', 'bold', 'HorizontalAlignment', 'left', 'ForegroundColor', [0 0.3 0.6]);
    
    constText = sprintf(['• Rated Power: 25 MVA\n' ...
                         '• Rated Line Voltage: 13.8 kV\n' ...
                         '• Frequency / Poles: 60 Hz / 2-Pole\n' ...
                         '• Connection: Y-connected\n' ...
                         '• Armature Resistance (Ra): 0.24 Ohms per phase\n' ...
                         '• Base Impedance (Z_base): ~7.62 Ohms\n' ...
                         '• Short-Circuit Ratio (SCR): 1.14 (Fixed for this machine)']);
    
    % Text color set to BLACK ([0 0 0]) as requested
    uicontrol('Style', 'text', 'String', constText, 'Position', [20, 540, 400, 130], ...
        'FontSize', 10, 'HorizontalAlignment', 'left', 'BackgroundColor', [0.95 0.95 0.95], 'ForegroundColor', [0 0 0]);

    % 2. DYNAMIC SLIDERS (Bottom Left)
    uicontrol('Style', 'text', 'String', 'DYNAMIC OPERATING POINT (SLIDERS):', 'Position', [20, 500, 450, 25], ...
        'FontSize', 11, 'FontWeight', 'bold', 'HorizontalAlignment', 'left', 'ForegroundColor', [0 0.3 0.6]);
    
    % Slider 1: Field Current
    uicontrol('Style', 'text', 'String', 'Field Current, A :', 'Position', [20, 450, 220, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');
    sldIf = uicontrol('Style', 'slider', 'Min', 320, 'Max', 570, 'Value', 320, 'Position', [240, 450, 160, 20]);
    txtIf = uicontrol('Style', 'text', 'String', '320.0', 'Position', [410, 450, 60, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');

    % Slider 2: Line Voltage
    uicontrol('Style', 'text', 'String', 'Line Voltage, kV :', 'Position', [20, 390, 220, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');
    sldVoc = uicontrol('Style', 'slider', 'Min', 13.0, 'Max', 16.0, 'Value', 13.0, 'Position', [240, 390, 160, 20]);
    txtVoc = uicontrol('Style', 'text', 'String', '13.00', 'Position', [410, 390, 60, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');

    % Slider 3: Extrapolated air-gap voltage
    uicontrol('Style', 'text', 'String', 'Extrapolated air-gap voltage, kV :', 'Position', [20, 330, 220, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');
    sldVag = uicontrol('Style', 'slider', 'Min', 15.4, 'Max', 27.4, 'Value', 15.4, 'Position', [240, 330, 160, 20]);
    txtVag = uicontrol('Style', 'text', 'String', '15.40', 'Position', [410, 330, 60, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');

    % Slider 4: Armature Current
    uicontrol('Style', 'text', 'String', 'Armature Current, A :', 'Position', [20, 270, 220, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');
    sldIsc = uicontrol('Style', 'slider', 'Min', 1040, 'Max', 1885, 'Value', 1040, 'Position', [240, 270, 160, 20]);
    txtIsc = uicontrol('Style', 'text', 'String', '1040.0', 'Position', [410, 270, 60, 20], 'HorizontalAlignment', 'left', 'FontWeight', 'bold');

    % 3. LIVE CALCULATIONS DISPLAY (Top Right)
    uicontrol('Style', 'text', 'String', 'LIVE CALCULATIONS AT CURRENT POINT:', 'Position', [520, 675, 550, 25], ...
        'FontSize', 11, 'FontWeight', 'bold', 'HorizontalAlignment', 'left', 'ForegroundColor', [0 0.3 0.6]);
    
    lblA = uicontrol('Style', 'text', 'String', '', 'Position', [520, 630, 600, 25], 'HorizontalAlignment', 'left', 'FontSize', 10, 'ForegroundColor', [0.6 0 0]);
    lblB = uicontrol('Style', 'text', 'String', '', 'Position', [520, 600, 600, 25], 'HorizontalAlignment', 'left', 'FontSize', 10, 'ForegroundColor', [0 0 0.6]);
    lblC = uicontrol('Style', 'text', 'String', '', 'Position', [520, 570, 600, 25], 'HorizontalAlignment', 'left', 'FontSize', 10, 'ForegroundColor', [0.6 0.3 0]);
    lblD = uicontrol('Style', 'text', 'String', '', 'Position', [520, 540, 600, 25], 'HorizontalAlignment', 'left', 'FontSize', 10, 'ForegroundColor', [0 0.5 0]);

    % 4 Separate Buttons for each part
    uicontrol('Style', 'pushbutton', 'String', 'Show Part (a)', 'Position', [520, 490, 110, 30], 'Callback', @(~,~) msgbox(get(lblA, 'String'), 'Part (a) Result'), 'FontWeight', 'bold');
    uicontrol('Style', 'pushbutton', 'String', 'Show Part (b)', 'Position', [640, 490, 110, 30], 'Callback', @(~,~) msgbox(get(lblB, 'String'), 'Part (b) Result'), 'FontWeight', 'bold');
    uicontrol('Style', 'pushbutton', 'String', 'Show Part (c)', 'Position', [760, 490, 110, 30], 'Callback', @(~,~) msgbox(get(lblC, 'String'), 'Part (c) Result'), 'FontWeight', 'bold');
    uicontrol('Style', 'pushbutton', 'String', 'Show Part (d)', 'Position', [880, 490, 110, 30], 'Callback', @(~,~) msgbox(get(lblD, 'String'), 'Part (d) Result'), 'FontWeight', 'bold');

    % 4. GRAPH AREA (Bottom Right)
    ax = axes('Units', 'pixels', 'Position', [580, 60, 520, 380]);

    % ================= INTERACTION & CALLBACKS =================

    % Add slider listeners for continuous update
    addlistener(sldIf,  'ContinuousValueChange', @(~,~) processSliderChange('If'));
    addlistener(sldVoc, 'ContinuousValueChange', @(~,~) processSliderChange('Voc'));
    addlistener(sldVag, 'ContinuousValueChange', @(~,~) processSliderChange('Vag'));
    addlistener(sldIsc, 'ContinuousValueChange', @(~,~) processSliderChange('Isc'));
    
    % Fallback for older MATLAB versions
    set(sldIf,  'Callback', @(~,~) processSliderChange('If'));
    set(sldVoc, 'Callback', @(~,~) processSliderChange('Voc'));
    set(sldVag, 'Callback', @(~,~) processSliderChange('Vag'));
    set(sldIsc, 'Callback', @(~,~) processSliderChange('Isc'));

    % Initialize system at 320A on startup
    processSliderChange('If');

    % ================= MAIN LOGIC FUNCTION =================
    
    function processSliderChange(source)
        if isUpdating; return; end % Prevent infinite loop
        isUpdating = true;
        
        % Determine the 'Field Current (If)' based on which slider moved
        switch source
            case 'If'
                current_If = get(sldIf, 'Value');
            case 'Voc'
                val = get(sldVoc, 'Value');
                current_If = interp1(Voc_vec, If_vec, val, 'linear');
            case 'Vag'
                val = get(sldVag, 'Value');
                current_If = interp1(Vag_vec, If_vec, val, 'linear');
            case 'Isc'
                val = get(sldIsc, 'Value');
                current_If = interp1(Isc_vec, If_vec, val, 'linear');
        end
        
        % Interpolate the other values based on the common 'If'
        current_Voc = interp1(If_vec, Voc_vec, current_If, 'linear');
        current_Vag = interp1(If_vec, Vag_vec, current_If, 'linear');
        current_Isc = interp1(If_vec, Isc_vec, current_If, 'linear');
        
        % Update all Sliders and Text boxes to reflect the unified point
        set(sldIf,  'Value', current_If);  set(txtIf,  'String', sprintf('%.1f', current_If));
        set(sldVoc, 'Value', current_Voc); set(txtVoc, 'String', sprintf('%.2f', current_Voc));
        set(sldVag, 'Value', current_Vag); set(txtVag, 'String', sprintf('%.2f', current_Vag));
        set(sldIsc, 'Value', current_Isc); set(txtIsc, 'String', sprintf('%.1f', current_Isc));
        
        % --- DYNAMIC MATHEMATICAL CALCULATIONS ---
        S_rated = 25e6; V_L_rated = 13.8e3;
        Z_base = ((V_L_rated / sqrt(3))^2) / (S_rated / 3); % ~7.6176 Ohms
        
        % (a) Unsaturated Xs = Vag(phase) / Isc
        E_phi = (current_Vag * 1000) / sqrt(3);
        Xs_unsat = E_phi / current_Isc;
        Xs_unsat_pu = Xs_unsat / Z_base;
        set(lblA, 'String', sprintf('Part (a) Unsaturated Xs = %.3f Ohms/phase  |  %.3f pu', Xs_unsat, Xs_unsat_pu));
        
        % (b) and (c) Saturated Xs = Voc(phase) / Isc
        V_phi = (current_Voc * 1000) / sqrt(3);
        Xs_sat = V_phi / current_Isc;
        Xs_sat_pu = Xs_sat / Z_base;
        
        set(lblB, 'String', sprintf('Part (b) Saturated Xs at current point = %.3f Ohms/phase  |  %.3f pu', Xs_sat, Xs_sat_pu));
        set(lblC, 'String', sprintf('Part (c) Saturated Xs at current point = %.3f Ohms/phase  |  %.3f pu', Xs_sat, Xs_sat_pu));
        
        % (d) SCR (Fixed structural characteristic of the generator = 1.14)
        set(lblD, 'String', 'Part (d) Short-Circuit Ratio (SCR) = 1.14');
        
        % --- UPDATE GRAPH & DRAW MARKERS FOR CURRENT OPERATING POINT ---
        cla(ax); % Clear axes
        
        % Scale down the current for visualization on the same graph as voltage
        Isc_scaled_vec = Isc_vec ./ 100;
        current_Isc_scaled = current_Isc / 100;

        % Draw the 3 main characteristic lines
        plot(ax, If_vec, Vag_vec, 'r--', 'LineWidth', 1.5); hold(ax, 'on');
        plot(ax, If_vec, Voc_vec, 'b-', 'LineWidth', 2);
        plot(ax, If_vec, Isc_scaled_vec, 'g-', 'LineWidth', 2);
        
        % Draw moving markers (circles) at the current dynamic operating point
        plot(ax, current_If, current_Vag, 'ro', 'MarkerSize', 8, 'MarkerFaceColor', 'r');
        plot(ax, current_If, current_Voc, 'bo', 'MarkerSize', 8, 'MarkerFaceColor', 'b');
        plot(ax, current_If, current_Isc_scaled, 'go', 'MarkerSize', 8, 'MarkerFaceColor', 'g');
        
        % Graph Formatting
        grid(ax, 'on');
        xlabel(ax, 'Field Current (A)', 'FontWeight', 'bold');
        ylabel(ax, 'Values (kV and Amps/100)', 'FontWeight', 'bold');
        title(ax, 'Live Generator Characteristics Curve Tracer');
        legend(ax, {'Air-Gap Line (Vag)', 'Open-Circuit Curve (Voc)', 'Short-Circuit Line (Isc/100)'}, 'Location', 'northwest');
        
        % Reset update flag
        isUpdating = false;
    end
end
